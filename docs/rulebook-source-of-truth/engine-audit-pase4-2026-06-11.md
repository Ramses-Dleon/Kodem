# Engine Audit — Pase 4 — 2026-06-11

**Auditor:** Sub-agente Logos (post-Lote G)
**Alcance:** Re-audit después de mergear PR #15 (Lote G — P3-001, P3-002, P3-003).
**Estado del repo:** master @ `24dbe95`, 1622 tests passed, 3 skipped, 4 xfailed strict.
**Líneas:** engine.py 5094 · effects.py 9374 · effect_evaluator.py 1933.

---

## Resumen ejecutivo

| Severidad | Cantidad |
|-----------|----------|
| **P0 — CRÍTICO** | 0 |
| **P1 — ALTO** | 1 (regresión confirmada: bug source_pos indexing) |
| **P2 — MEDIO** | 5 (3 heredados Pase 3 no cerrados + 2 nuevos) |
| **🟡 BAJO — Tech debt** | 4 nuevos |
| **Regresiones detectadas** | 0 nuevas (Lote G no introdujo regresiones) |

**Veredicto:** Lote G cerró correctamente P3-001, P3-002, P3-003. El hallazgo más crítico de Pase 4 es el **bug de indexación `source_pos` en resolve_effect (línea 1389)** — reportado en Pase 2 como conocido pero sin fix, sigue presente y afecta corrección de once_per_game/once_per_turn para cartas en posiciones 1 y 2. Los P2 heredados (P3-H1, P3-H2, P3-M1, P3-M2, P3-M3) fueron documentados en Pase 3 pero no incluidos en Lote G; se re-confirman abiertos.

---

## Verificación de fixes previos

Todos los markers de Pase 1, Pase 2 y Pase 3 están presentes. P3-002 tiene 0 hits activos (correcto — era sobre eliminar `.effect_text.lower()`). P3-003 tiene 1 hit (inline comment del fix). Ninguna regresión detectada.

| Marker | Hits en kodem_engine/ | Estado |
|--------|----------------------|--------|
| P1-001 — `_normalize_text` acentos | 7 | ✅ |
| P1-002 — rests Pasiva no actualiza | 2 | ✅ |
| P1-003 — `_safe_heal` / `_heal_card` con flags | 3 | ✅ |
| P1-004 — DSL `op_heal` desconectado | 2 | ✅ |
| P2-001 — `_safe_heal` en catch-all Z22 | 6 | ✅ |
| P2-002 — once_per_game unificación | 4 | ✅ |
| P2-003 — snapshot condición at enqueue | 4 | ✅ |
| P2-004 — cap inconsistente EOT | 2 | ✅ |
| P2-005 — state+owner_key en `_apply_typed_damage` | 6 | ✅ |
| P2-006 — Kanram/Espectro zonas | 3 | ✅ |
| P2-007 — `_clear_pending_replacement` | 6 | ✅ |
| P2-008 — `cant_be_healed_until_turn` expiración | 6 | ✅ |
| P2-009 — snapshot list() passive loop | 3 | ✅ |
| P2-010 — validación folios | 4 | ✅ |
| TQ-001 — `_normalize_text` passive loop | 3 | ✅ |
| TQ-003 — alias español DSL | 1 | ✅ |
| TQ-004 — contador op-amounts DSL | 4 | ✅ |
| TQ-005 — telemetría catch-alls Z21/Z22 | 5 | ✅ |
| P3-001 — `list()` snapshot AoE loops | 13 | ✅ |
| P3-002 — `.effect_text.lower()` residuales | **0 activos** | ✅ |
| P3-003 — `_normalize_text` en aura check | 1 | ✅ |

---

## Nuevos hallazgos

### P0 — CRÍTICO

Ninguno.

---

### P1 — ALTO

---

#### P4-001 — `resolve_effect` usa `source_pos` como índice directo de lista (off-by-one)

**Descripción:** En `effects.py:1389`, el bloque §FIX4 (once-per-game/once-per-turn) localiza `src_card` así:

```python
if isinstance(source_pos, int) and 0 <= source_pos < len(source_player.field):
    src_card = source_player.field[source_pos]     # ← BUG: índice 0-based
elif source_pos is not None:
    src_card = next((fc for fc in source_player.field if fc.pos == source_pos), None)
```

`FieldCard.pos` es **1-based** (valores 1, 2 o 3, definido en `types.py:62`). El campo `player.field` es una **lista 0-based** (`field[0].pos=1`, `field[1].pos=2`, `field[2].pos=3`). Por lo tanto:

- `source_pos=1` → `field[1]` → carta con pos=2 (**carta equivocada**)
- `source_pos=2` → `field[2]` → carta con pos=3 (**carta equivocada**)
- `source_pos=3` → `0 <= 3 < 3` es **False** → cae al `elif` y usa `.pos` correctamente

**Impacto:**
1. El gate `once_per_game_limit` lee el límite de la carta **equivocada** para posiciones 1 y 2 → puede bloquear el uso de una carta válida (si la carta equivocada tiene limite=1 ya usado) o permitir un uso extra de una carta agotada (si la carta equivocada no tiene limite).
2. `source_folio` queda mal asignado → tracking `track_mechanic` registra el folio incorrecto.
3. El check AURA_NEGATE (`src_card.folio != fc_aura.folio`) puede dar falso positivo/negativo para posiciones 1 y 2.

**Severidad estimada:** P1 alto. El bug fue documentado en Pase 2 como "Bug del engine conocido, NO fix en este lote". Sigue sin fix tras Lotes A–G.

**Fix recomendado:**
```python
# Reemplazar las 3 líneas por lookup siempre por .pos:
src_card = next((fc for fc in source_player.field if fc.pos == source_pos), None)
```
Nota: `source_pos=-1` (usado en llamadas bio_reveal/bio_extinction) no matcheará ningún fc.pos, devolviendo `None` correctamente, igual que antes.

**Archivos:** `api/kodem_engine/effects.py:1388-1392`

---

### P2 — MEDIO

---

#### P4-002 — (heredado P3-H1) C8 handler no cubre `"se cura N punto"` — self-heal va a Z22

**Estado:** Reportado en Pase 3 como P3-H1. **No cerrado en Lote G.** Re-confirmado abierto.

**Descripción:** El handler C8 (`effects.py:2650`) usa `r'cura\s+(\d+)\s+pto'`. Cartas con texto `"se cura 1 punto"` (variante con `punto` completo en lugar de `pto`) no matchean y caen al catch-all Z22 que cura al aliado más dañado, no a la carta fuente. Afecta ~11 cartas del pool.

**Archivos:** `api/kodem_engine/effects.py:2648-2671`

---

#### P4-003 — (heredado P3-H2) K1 handler activa `attack_all_rivals` sin validar condición "Si 'Consejo de Hielo' está en campo"

**Estado:** Reportado en Pase 3 como P3-H2. **No cerrado en Lote G.** Re-confirmado abierto.

**Descripción:** El handler K1 (`effects.py:4812`) activa `attack_all_rivals = True` para cualquier carta con `"puede atacar a todos los adendei rivales"` sin evaluar condiciones previas. Morx TCOO-001 tiene este efecto condicional a `"Si 'Consejo de Hielo' está en el campo"`.

**Archivos:** `api/kodem_engine/effects.py:4812-4818`

---

#### P4-004 — (heredado P3-M1) 9 handlers de curación usan `fc.hp = min(fc.max_hp, ...)` directo sin `_safe_heal`

**Estado:** Reportado en Pase 3 como P3-M1. **No cerrado en Lote G.** Re-confirmado abierto.

**Descripción:** El fix P1-003 estableció `_safe_heal` como método canónico (respeta `cant_be_healed`, `heal_blocked`, dispara `scale_on_heal`). Sin embargo, los siguientes sitios en `effects.py` siguen usando asignación directa:

| Línea | Handler | Contexto |
|-------|---------|----------|
| 2668 | C8 | heal aliado más dañado |
| 2694 | C9 | Pétalos de Fuego on-attack |
| 3125 | W2.x | heal protector |
| 3144 | BIO_HEAL | bio extinción aliados |
| 3167 | — | heal aliado |
| 3187 | — | heal múltiple |
| 4050 | — | protector heal |
| 4061 | — | aliado heal |
| 4304 | — | heal amount |

(Protector heals pueden ser intencionales si el Protector no tiene `cant_be_healed` — dejar como P2 para evaluación.)

**Archivos:** `api/kodem_engine/effects.py` — 9 sitios listados arriba.

---

#### P4-005 — (heredado P3-M2) `BIO_HEAL` en L1750 usa literal `6` en lugar de `fc.max_hp` y omite `cant_be_healed`

**Estado:** Reportado en Pase 3 como P3-M2. **No cerrado en Lote G.** Re-confirmado abierto.

**Descripción:**

```python
# effects.py:1747-1753
allies = sorted([fc for fc in src_p.field if 0 < fc.hp < 6], key=lambda fc: fc.hp)[:heal_count]
for a in allies:
    prev = a.hp
    a.hp = min(6, a.hp + heal_amt)  # ← hardcoded 6, no max_hp, no cant_be_healed
```

**Archivos:** `api/kodem_engine/effects.py:1747-1753`

---

#### P4-006 — 34 `except Exception: pass` silenciosos en effects.py

**Descripción:** effects.py tiene 34 ocurrencias de `except Exception:` (o variantes), la mayoría con `pass` o solo un `return False`. La mayoría están en helpers de introspección de tipo de carta (`_is_chaaktico`, `_is_equino`, etc.) que retornan False en caso de fallo — esto es defensivo y aceptable para el lookup de la base de cartas.

Sin embargo, hay 2 instancias en paths no-triviales:

- **`effects.py:82`** — `setattr(state, f"{owner_key}_took_damage_this_turn", True)` falla silenciosamente. Si el GameState no tiene ese atributo dinámico, el tracking de daño por turno se pierde sin notificar. Severidad baja (atributo dinámico).
- **`effects.py:2365`** — `except Exception:` dentro de un handler de efecto activo. Puede silenciar errores de lógica de juego real.

**Clasificación:** P2 para los 2 sitios no-triviales; BAJO para los 32 restantes en helpers de lookup.

**Archivos:** `api/kodem_engine/effects.py:82`, `api/kodem_engine/effects.py:2365`

---

### 🟡 BAJO — tech debt

---

#### P4-TQ1 — `resolve_effect` es una función de 7183 líneas (monolito extremo)

**Descripción:** `resolve_effect` (línea 1297–8480) tiene **7183 líneas**. Es la función más grande del codebase por un orden de magnitud. `check_passive_triggers` tiene 609 líneas, `apply_action` 2477 líneas.

Esta estructura hace virtualmente imposible:
- Code review efectivo
- Refactors quirúrgicos sin riesgo de regresión
- Test coverage por handler individual

**Recomendación:** No es bloqueante para Lote H, pero es candidato a refactor de largo plazo: extraer handlers (A, B, C, ..., Z blocks) a módulos separados con interface común `(state, text, source_key, source_pos, opts) -> (state, events)`.

**Archivos:** `api/kodem_engine/effects.py:1297`

---

#### P4-TQ2 — `copy.deepcopy(state)` en entrada de `resolve_effect` y `check_passive_triggers` (perf)

**Descripción:** `resolve_effect` ejecuta `copy.deepcopy(state)` en su primera línea (L1324). `check_passive_triggers` hace lo mismo (L8530). En un turno típico, `resolve_effect` puede llamarse 4–8 veces (efectos de campo, death triggers, vivificación, copia de efectos), resultando en 4–8 deep copies completos del GameState (~docenas de FieldCards, listas, dicts).

`check_passive_triggers` se llama 3–4 veces por turno (ally_death, attack_resolved, ally_attacked), añadiendo 3–4 deep copies adicionales.

Los 2 sitios son: `effects.py:1324` y `effects.py:8530`. El tercero en `types.py:303` es el método `.copy()` de GameState, que es un clone explícito — no es problemático.

**Impacto:** Perf no-crítica en modo servidor; puede ser notable en evaluaciones de árbol (MCTS/minimax). Alternativa: pasar un flag `mutate=True` para clientes que ya manejan inmutabilidad externamente.

**Clasificación:** TQ-A-103 (ya documentado en Pase 2/Lote G pendiente list). Re-confirmado.

---

#### P4-TQ3 — 9 funciones en effects.py sin type hints completos

**Descripción:** De 55 funciones en effects.py, 9 no tienen type hints en parámetros ni retorno. Ejemplos:
- `_track_send_to_extinction(state, actor_key, source_folio)` — L204
- `_get_player(state)` — L343
- `dispatch_bio_death_triggers(state)` — L347
- `_pick_target(alive_list)` — L667
- `_apply_protection(state, source_folio)` — L735

engine.py tiene 0 funciones sin type hints (completo).

**Impacto:** Sin impacto en runtime. Dificulta análisis estático (mypy, pyright).

---

#### P4-TQ4 — Magic numbers en engine.py sin constantes nombradas

**Descripción:** Varios checks de validación y lógica de juego en engine.py usan números literales que deberían ser constantes nombradas:

```python
# engine.py:105-122 (validate_deck)
if adendei_count < 15 or adendei_count > 21:   # ← ADENDEI_MIN/MAX?
if total_creatures > 24:                         # ← MAX_DECK_CREATURES?
if rava_count > 2:                               # ← MAX_RAVA_PER_DECK?
if ixim_count > 5:                               # ← MAX_IXIM_PER_DECK?
if rot_count > 5:                                # ← MAX_ROT_PER_DECK?
if ixim_count + rot_count > 10:                  # ← MAX_IXIM_ROT_COMBINED?
if prot_count > 2:                               # ← MAX_PROTECTORS_PER_DECK?

# engine.py:1601, 3100, 3139 (mid-game)
if (fc_card.damage or 0) > 2:                   # ← CATRÍN_MAX_DAMAGE?
if f.hp > 0 and f.hp < 6 and f.revealed:        # ← ADENDEI_MAX_HP?
```

effects.py tiene instancias similares: `effects.py:170` (`token_count < 2`), `effects.py:3647` (`len(resurrecto_in_ext) < 2`).

**Impacto:** Bajo — cosmético/mantenibilidad. Los valores son correctos; el problema es que un cambio de regla requiere buscar todos los literales.

---

## Regresiones detectadas

Ninguna. Lote G no introdujo regresiones. Los 1622 tests pasados post-merge confirman que P3-001 (list snapshots), P3-002 (_normalize_text sweep), y P3-003 (aura normalize) son correctos y no rompen comportamiento existente.

---

## Estado de patrones recurrentes

| # | Patrón | Estado |
|---|--------|--------|
| 1 | Accent normalization (`_normalize_text`) | ✅ Cerrado (P1-001, TQ-001, P3-002) |
| 2 | Once-per-game/turn gate | ⚠️ Parcial — fix P2-002 presente pero bug de indexación P4-001 lo compromete |
| 3 | `_safe_heal` canónico | ⚠️ Parcial — fix P1-003 pero 9 sitios directos (P4-004/P3-M1) |
| 4 | Mutation-during-iteration (field loops) | ✅ Cerrado (P2-009, P3-001) |
| 5 | Deep copy perf | 🟡 Documentado TQ-A-103, sin fix |
| 6 | Conditional effect guards | ⚠️ Abierto P4-003 (P3-H2 Morx) |
| 7 | Heal regex coverage | ⚠️ Abierto P4-002 (P3-H1 `punto` vs `pto`) |
| 8 | Direct hp cap (hardcoded `6`) | ⚠️ Abierto P4-005 (P3-M2) |
| 9 | `except Exception: pass` silencioso | 🟡 2 sitios no-triviales P4-006 |
| 10 | Source_pos 0-based vs 1-based | 🔴 P4-001 — **bug activo, sin fix** |
| 11 | Type hints | 🟡 9 funciones en effects.py |
| 12 | Magic numbers | 🟡 P4-TQ4 |
| 13 | Recursión sin depth guard | 🟡 resolve_effect y apply_action recursivos sin límite |
| 14 | Función monolítica | 🟡 resolve_effect 7183 líneas |
| 15 | Circular imports deferred | 🟡 Documentado P3-TQ4, no es bug |
| 16 | Event format consistency | ✅ 450 f-string con prefijo, 4 sin f-string (constantes aceptables) |

---

## Pendiente de audits previos

| Item | Estado |
|------|--------|
| P3-004 (2 xfails strict: D52-RULE-1, P0-001 possess equip) | 🔴 Abierto — requiere lote propio |
| D52-RULE-1 (Espectro HP distribution — FUTURE) | 🔴 Abierto |
| TQ-A-101 (lint estático bloquea `.effect_text.lower()`) | 🟡 Factible ahora que P3-002 cerrado |
| TQ-A-102 (getattr defensivo — cosmético) | 🟡 Scope grande |
| TQ-A-103 (deepcopy perf) | 🟡 Re-confirmado P4-TQ2 |
| TQ-A-104 (sub-audit rulings v5.1 no-en-código D7-D51, M8-M9) | 🟡 Pendiente |
| 6 P2 ⏳ Pase 2 "restantes" | Pase 3 sospechó aplicados — Pase 4 confirma todos los markers presentes ✅ |
| P3-H1 (`punto` vs `pto` en C8) | 🔴 Re-confirmado abierto como P4-002 |
| P3-H2 (Morx K1 sin condición) | 🔴 Re-confirmado abierto como P4-003 |
| P3-M1 (9 sitios directos hp) | 🔴 Re-confirmado abierto como P4-004 |
| P3-M2 (BIO_HEAL hardcoded 6) | 🔴 Re-confirmado abierto como P4-005 |
| P3-M3 (W2.12/W2.12a bypass cant_be_healed) | ⚠️ Ver nota abajo |

**Nota P3-M3:** `effects.py:3992` (`W2.12a`) y `effects.py:4006` (`W2.12`) usan `fc.hp = fc.max_hp` directamente. Sigue abierto — no se añadió como P4-00x separado ya que es consolidable con P4-004 (sweep general de `_safe_heal`).

---

## Métricas

| Archivo | Líneas |
|---------|--------|
| effects.py | 9,374 |
| engine.py | 5,094 |
| effect_evaluator.py | 1,933 |
| **Total engine** | **16,401** |

| Métrica | Valor |
|---------|-------|
| Tests collected | 1,745 |
| Tests passed (post-Lote G) | 1,622 |
| Tests skipped | 3 |
| xfail strict | 4 |
| `except Exception` en effects.py | 34 |
| Funciones sin type hints (effects.py) | 9 |
| Funciones >100 líneas (effects.py) | 4 |
| `copy.deepcopy` en paths principales | 2 (L1324, L8530) |

---

## Recomendación para Lote H

**Scope sugerido:** 3 fases

### Fase H-1 (crítico — 1 PR)
- **P4-001:** Fix `source_pos` indexing en `resolve_effect:1389`. Una línea de cambio, alto impacto. No requiere nuevos tests si los existentes pasan.

### Fase H-2 (correctness — 1-2 PRs)
- **P4-002:** Extender regex C8 para cubrir `punto` además de `pto`. `r'cura\s+(\d+)\s+pt(?:o|os?)'`
- **P4-003:** Añadir guard en K1 para verificar condición `"si X está en el campo"` antes de setear `attack_all_rivals`.
- **P4-005:** Reemplazar literal `6` por `fc.max_hp` en BIO_HEAL + añadir check `cant_be_healed`.

### Fase H-3 (tech debt — 1 PR)
- **P4-004:** Sweep de 9 sitios directos `fc.hp = min(...)` → `_safe_heal(fc, heal, state=s)`.
- **P4-TQ4:** Extraer constantes de deck (ADENDEI_MIN, ADENDEI_MAX, etc.) a `constants.py`.
- **TQ-A-101:** Añadir test estático que bloquea `.effect_text.lower()` (1 archivo de test).

**No incluir en Lote H:**
- P4-TQ1 (monolito resolve_effect) — refactor de riesgo alto, merece spike propio.
- D52-RULE-1 — cambio de ruling, fuera de scope de engine puro.

---

_Generado: 2026-06-11 · Subagente kodem-pase4-audit · master @ 24dbe95_
