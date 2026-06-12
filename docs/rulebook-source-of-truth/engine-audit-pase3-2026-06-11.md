# Engine Audit — Pase 3 — 2026-06-11

**Auditor:** Logos (sesión principal post-merge Lotes A-F)
**Alcance:** Re-audit del motor Kódem TCG después de mergear 6 PRs (#9-#14) que cerraron 23+ hallazgos de Pase 1 y Pase 2.
**Estado del repo:** master @ `f1b00a2` (Lote F merged), 1612 tests passed, 3 skipped, 4 xfailed.
**Líneas:** engine.py 5094 · effects.py 9374 · effect_evaluator.py 1933 · total Python engine 20170.

---

## Resumen ejecutivo

- **P0 (crítico):** 0
- **P1 (alto):** 1
- **P2 (medio):** 3
- **🟡 BAJO (tech debt):** 4
- **Regresiones detectadas:** 0

Veredicto: **Estable.** Los 6 lotes A-F mantienen integridad. Hallazgos nuevos son refinamientos sobre patrones que el Pase 2 dejó parcialmente cubiertos, no bugs urgentes.

---

## Verificación de fixes previos

Todos los markers de los audits anteriores están presentes en el código (`grep` con conteo de sitios):

| Marker | Sitios | Estado |
|--------|--------|--------|
| P1-001 | 7 | ✅ Aplicado |
| P1-002 | 1 | ✅ Aplicado |
| P1-003 | 3 | ✅ Aplicado |
| P1-004 | 2 | ✅ Aplicado |
| P2-001 | 5 | ✅ Aplicado |
| P2-002 | 4 | ✅ Aplicado |
| P2-003 | 4 | ✅ Aplicado |
| P2-004 | 2 | ✅ Aplicado |
| P2-005 | 6 | ✅ Aplicado |
| P2-006 | 3 | ✅ Aplicado |
| P2-007 | 6 | ✅ Aplicado |
| P2-008 | 6 | ✅ Aplicado |
| P2-009 | 3 | ✅ Aplicado |
| P2-010 | 4 | ✅ Aplicado |
| TQ-001 | 3 | ✅ Aplicado (parcial: 12 `.lower()` quedan en effects.py para `vivificada`/`copia`/`activa` — ver TQ-A-101) |
| TQ-003 | 1 | ✅ Aplicado |
| TQ-004 | 4 | ✅ Aplicado |
| TQ-005 | 5 | ✅ Aplicado |

**Regresiones:** ninguna. Los markers no desaparecieron, el código adyacente no se revirtió.

---

## Nuevos hallazgos

### P1 — ALTO

**P3-001 — Loops sobre `player.field` que aplican `_apply_typed_damage` o muta `extinction` sin snapshot `list()` (13 sitios)**

- **Archivo:Líneas:** `effects.py` L2399, L2436, L2944, L2955, L4321, L5953, L6365, L7349, L7357, L7369, L7376, L8068, L8638.
- **Descripción:** El audit Pase 2 (P2-009) cerró el loop de `check_passive_triggers`. Pase 3 detecta 13 sitios adicionales con patrón:
  ```python
  for fc in opp.field:
      if fc.hp > 0:
          _apply_typed_damage(fc, dmg, DMG_EFFECT)
          # ...
  ```
  `_apply_typed_damage` no muta `opp.field` directamente, pero si un handler encadenado dispara `_sweep_dead` o un `death_trigger`, podría:
  - Reordenar `opp.field` vía `pop`/`remove`.
  - Causar skip/repeat sobre la misma carta.

  El audit Pase 2 P2-009 fix path: `for fc in list(player.field):`. Mismo patrón aplica aquí.

- **Severidad:** Pase 3 lo eleva a P1 por scope (13 sitios) y porque algunos son broad-damage handlers (Z21, AoE, etc.) donde la probabilidad de muerte encadenada es alta.

- **Fix sugerido:**
  ```python
  for fc in list(opp.field):   # P3-001 snapshot
      if fc.hp > 0:
          _apply_typed_damage(fc, dmg, DMG_EFFECT)
  ```

- **Tests sugeridos:**
  - `test_p3_001_aoe_damage_kills_mid_loop_does_not_skip` con 3 enemigos donde el 1° muere al recibir daño y dispara `death_trigger` que afecta el 2°.
  - Mutation test: cambiar `list(...)` por `...` directo y verificar que algún test falla.

---

### P2 — MEDIO

**P3-002 — `.lower()` puro en `effects.py` queda en 12 sitios (search keywords sin acentos)**

- **Archivo:Líneas:** `effects.py` L1405 (aura), L3711 + L3741 + L4160 + L6479 + L6488 + L6547 + L6555 (`vivificada`), L6600 + L7266 + L7307 (`activa`), L8703 (comentario).
- **Descripción:** TQ-001 del Pase 2 reemplazó 3 sitios con `_normalize_text`. Quedan 12 sitios que aún usan `.lower()`. La mayoría busca tokens sin acentos sutiles (`vivificada`, `copia`, `activa`), donde funcionar funciona, pero:
  - Inconsistencia con el patrón unificado de Pase 2 (TQ-001).
  - Si en el futuro alguien agrega un token con `é`/`í`/`ó` y se compara con `.lower()` plain, falla silenciosamente.
  - Bloqueante para la regla de lint sistémica que el audit Pase 2 puso en pending (TQ pendiente: `Regla lint sistémica .lower() → _normalize_text`).
- **Fix sugerido:** Reemplazar los 12 sitios por `_normalize_text(...)`. Es mecánico y de bajo riesgo.
- **Tests sugeridos:** Test estático que graba 0 ocurrencias de `\.effect_text\.lower\(\)` en effects.py.

---

**P3-003 — Aura "Zaykan Anulación" (L1405) busca tokens en aura_text con `.lower()`, no detecta acentos en el texto de fuente**

- **Archivo:Líneas:** `effects.py` L1400-1412.
- **Descripción:**
  ```python
  aura_text = aura_card.effect_text.lower()
  if 'mientras' in aura_text and 'los efectos' in aura_text and 'negados' in aura_text:
      # AURA_NEGATE: cancela TODOS los efectos de field rivales
      return s, events
  ```
  Si la carta tiene `"mientras está en el campo, sus efectos son negados"` (con tilde en `está`), `.lower()` sin de-acentuar permite el match porque `mientras`/`efectos`/`negados` no llevan tilde. Pero si un autor agrega keyword acentuado (`anulación`/`negación`), el handler falla silenciosamente.
- **Severidad:** P2 (no causa bug hoy con cards.json actual, pero es regresión futura latente y aura tiene impacto global — niega TODOS los efectos del rival).
- **Fix sugerido:** Migrar a `_normalize_text` y agregar test que use carta con keywords acentuados.

---

**P3-004 — 2 xfails strict abiertos desde commit `6a304b4` (~1.5 meses)**

- **Archivos:** `tests/regression/test_d52_espectro_unpossessed_rules.py:244`, `tests/regression/test_p0_001_possess_equip_no_duplication.py:251`.
- **Descripción:** Ambos xfails están en el commit que abrió el ticket D52-RULE-1 / P0-001 (regla Espectros sin poseer + duplicación equips). Llevan 1.5 meses abiertos sin resolución. Pase 2 los menciona en "pending".
- **Riesgo:** xfail strict → si el bug se arregla accidentalmente, el test pasa y aborta con `XPASS` strict, bloqueando suite. Si se acumulan demasiado tiempo, dejan de tener señal.
- **Fix sugerido:**
  - O resolver los bugs (D52-RULE-1 sigue en backlog post-Lote A).
  - O removerlos a `@pytest.mark.skip` con TODO explícito y fecha.
  - O convertirlos a `xfail(strict=False)` mientras tanto.

---

### 🟡 BAJO — tech debt

**TQ-A-101 — Migrar los 12 `.lower()` restantes a `_normalize_text` (recubre P3-002, tracking separado)**

Idéntico al P3-002 pero como tarea de migración mecánica. Idealmente se hace junto con la regla de lint que prohíbe `\.effect_text\.lower\(\)`.

---

**TQ-A-102 — `getattr(fc, 'folio', None)` aparece 16+ veces en effects.py**

- **Patrón:** `getattr(fc, 'folio', None)` cuando `fc` es FieldCard (que siempre tiene `folio: str`).
- **Riesgo:** enmascara typos (`fc.folioo` no crashea, devuelve None). Ya marcado en audit Pase 1 P2-010 punto 4. No es bug, pero indica falta de typing strict (`@dataclass(slots=True, frozen=False)` con `__slots__` lo prevendría).
- **Fix sugerido:** Reemplazar por `fc.folio` directo (FieldCard garantiza el atributo). En sitios genéricos sobre FieldCard|Protector|None, usar `getattr` solo cuando realmente puede no existir.

---

**TQ-A-103 — Suite tarda 63-72s para 1612 tests (~24-26ms/test). Hot paths con `copy.deepcopy` por turno completo.**

- **Archivos:** `effects.py:1304` (`s = copy.deepcopy(state)`), `engine.py:multiple`.
- **Descripción:** `resolve_effect` siempre deep-copia el estado al entrar. En tests masivos esto domina el wall-time. Si alguna vez se quiere correr 100k matches simulados (ELO/balance), el deepcopy es el cuello.
- **Fix sugerido:** Estrategia de copy-on-write o `dataclasses.replace` selectivo (no implementar hoy, anotar deuda).

---

**TQ-A-104 — Rulings v5.1 no referenciados en código (cross-check)**

El sub-agente Pase 3 estaba investigando esto cuando se cortó. Los rulings que aparecen en `rulings-v5.1.md` pero no en código (grep negativo):
- `D7`, `D8`, `D10`, `D11`, `D12`, `D13`, `D14`, `D20`, `D23`, `D24`, `D27`, `D28`, `D29`, `D30`, `D31`, `D32`, `D33`, `D36`, `D46`, `D50`, `D51`
- `M8`, `M9`

Pendiente: verificar uno por uno si cada ruling tiene impacto mecánico (algunos son aclaraciones de timing o de UI, no requieren código). Esto debería ser un sub-audit dedicado.

---

## Regresiones detectadas

**Ninguna.** Los markers de los 23+ fixes de Pase 1+2 siguen presentes. Suite verde post-merge (1612 passed). No hay evidencia de que algún fix previo se haya revertido durante los Lotes A-F.

---

## Estado de patrones recurrentes

| # | Patrón | Hallazgo en Pase 3 |
|---|--------|-------------------|
| 1 | `.lower()` sin `_norm()` | P3-002, P3-003 (12 sitios remanentes) |
| 2 | Mutaciones in-place sobre zonas sin restaurar | Nada nuevo |
| 3 | Triggers después de reset de flags | Nada nuevo |
| 4 | Composiciones rotas con D52 | P3-004 (xfails abiertos) |
| 5 | once_per_game/once_per_turn mal trackeado | Nada nuevo |
| 6 | Counter-effects con cartas muertas post-daño | Nada nuevo |
| 7 | `subtype`/`name` sin normalizar | Nada nuevo |
| 8 | `damage`/`heal`/`rest` sin `protected_from_effects` | Nada nuevo |
| 9 | `getattr` defensivo | TQ-A-102 (cosmético) |
| 10 | Loops sobre `player.field` post-sweep | **P3-001** (13 sitios) |
| 11 | `fc.hp = ...` directo | Verificado: solo legítimos (sacrifice/zone-move) |
| 12 | `fc.folio = ""` sin mover a zona | Verificado: todos van junto con extinction o mazo append |
| 13 | `copy.deepcopy` en hot paths | TQ-A-103 (deuda perf) |
| 14 | Import circular engine ↔ effects | Verificado: no hay circular |
| 15 | Rulings v5.1 no en código | TQ-A-104 (sub-audit pendiente) |
| 16 | xfail strict abiertos | P3-004 (2 xfails) |

---

## Pendiente de audits previos

- **TQ-002 Pase 2** — Dual-mode harness verification (scope grande, test infra, no es bug)
- **D52-RULE-1** — Refactor desde Lote A (relacionado con P3-004)
- **Regla lint sistémica `.lower()` → `_normalize_text`** — Tracking como P3-002 + TQ-A-101
- **6 P2 ⏳ Pase 2 supuestamente "no aplicados"** — Verificación de Lote F encontró que P2-007 y P2-008 SÍ estaban aplicados (marker format diferente). Los demás "pendientes" pueden estar en la misma situación. **Acción recomendada:** correr `grep -E "P2-00[1-9]|P2-010" api/kodem_engine/*.py` y categorizar cada uno como aplicado/no aplicado antes de planificar Lote G.

---

## Métricas

| Métrica | Valor |
|---------|-------|
| Líneas engine.py | 5094 |
| Líneas effects.py | 9374 |
| Líneas effect_evaluator.py | 1933 |
| Total Python motor | 20170 |
| Tests passing | 1612 |
| Tests skipped | 3 |
| Tests xfailed strict | 4 |
| Markers PX-NNN aplicados | 18 (P1: 4, P2: 10, TQ: 4) |
| Suite duración | 63-72s |

---

## Recomendación para Lote G

Si el objetivo es **cierre limpio**:
- **P3-001** (loops sin snapshot): mecánico, ~30 min, 13 sitios + 1-2 tests.
- **P3-002 + TQ-A-101** (12 `.lower()` → `_normalize_text`): mecánico, ~20 min.
- **P3-003** (aura): incluido en P3-002.
- **P3-004** (xfails): NO incluir aquí; requiere resolver D52-RULE-1 que es lote propio.

Estimación Lote G: ~1h trabajo + tests. Cierra ~25 sitios de tech debt sin scope-creep.

---

**Generado:** 2026-06-11 ~22:00 CDMX
**Próximo paso sugerido:** Ramsés revisa este documento → confirma scope Lote G → procedo.
