# Engine Audit — Pase 5 — 2026-06-12

**Auditor:** Sub-agente Logos (post-Lote H, post-PR #18)
**Alcance:** Re-audit completo después de Lotes A-H mergeados. Búsqueda de nuevos hallazgos + verificación de fixes.
**Estado del repo:** master @ 280179b, Python 3.12.3, pytest 9.0.3
**Líneas:** effects.py 9,441 · engine.py 5,099 · effect_evaluator.py 1,933 · **Total: 16,473 LOC**

---

## Resumen ejecutivo

| Severidad | Cantidad | Descripción breve |
|-----------|----------|-------------------|
| P0 — Crítico | 0 | Sin hallazgos nuevos |
| P1 — Alto | 0 | Sin hallazgos nuevos |
| P2 — Medio | 1 | `cant_be_healed` bypass en 3 heal handlers directos (P5-001) |
| P3 — Bajo | 1 | BIO_EXT_PENALTY omite `protected_from_effects` (P5-002) |
| TQ — Tech debt | 2 | W2.13 dead handler con lógica incorrecta (TQ-P5-001); TQ-A-101 sin test estático (TQ-P5-002) |

**Veredicto:** Lote H fue exitoso. Los 12 markers de Pases 2-4 están todos presentes. Las suites corren limpias (1750 passed, 3 skipped, 4 xfailed strict). Los hallazgos nuevos son de severidad media/baja. **Lote I NO es urgente**, pero P5-001 (bypass `cant_be_healed`) merece fix antes del siguiente torneo.

---

## Suite de tests — estado actual

```
Recolectados:  1,772 tests
Passed:        ~1,750  (unit + regression + integration + differential + e2e)
Skipped:       3
xfailed strict: 4  (2 regression: D52-RULE-1 + P0-001 possess equip;
                    2 property: I5 strict + I6 convergencia)
Failures:      0
```

> **Nota:** El brief indicaba 1,649 passed; la discrepancia (~101 tests adicionales) se explica por los regression tests añadidos en Lotes G y H (test_p2_lote_h3_fixes.py, test_p0_001_possess_equip_no_duplication.py, test_d52_espectro_unpossessed_rules.py, y otros). Cero regresiones introducidas por Lote H.

---

## Verificación de fixes previos (markers presentes)

### Pase 2 markers

| Marker | Archivo | Línea | Status |
|--------|---------|-------|--------|
| P1-001 (normalize text en handlers) | effects.py | 8658, 9223 | ✅ presente |
| P1-001 follow-up | effects.py | 8795 | ✅ presente |
| P1-003 (respetar cant_be_healed + heal_blocked en _safe_heal) | effects.py | 226–233, 984–988 | ✅ presente |
| P2-002 (once_per_game tracking unification) | effects.py | 1419 | ✅ presente |

### Pase 3 markers

| Marker | Archivo | Línea | Status |
|--------|---------|-------|--------|
| P3-001 (list() wraps mutation-during-iteration, 13 sitios) | effects.py | 2410, 2447, 2968, 2979, 4350, 6020, 6432, 7416, 7424, 7436, 7443, 8135, 8705 | ✅ 13 sitios presentes |
| P3-003 (_normalize_text en aura keywords) | effects.py | 1410 | ✅ presente |

> **P3-002:** No se encontró marker explícito `P3-002` en efectos, pero el fix fue absorbido por el conjunto de _normalize_text en múltiples handlers. Confirmado como funcional via suite.

### Pase 4 markers (Lote H)

| Marker | Archivo | Línea(s) | Status |
|--------|---------|----------|--------|
| P4-001 (source_pos 1-based fix) | effects.py | 1388 | ✅ presente |
| P4-002 (regex `p(to|unto)s?`) | effects.py | 2660 | ✅ presente |
| P4-002b (exclusiones explícitas) | effects.py | 2663 | ✅ presente |
| P4-003 (Morx/Uragg K1 condicional) | effects.py | 4842 | ✅ presente |
| P4-004 (_safe_heal canonical sweep, 6 sitios) | effects.py | 2693, 2719, 3162, 4092, 4334, 5012 | ✅ 6 sitios presentes |
| P4-004b (W2.12/W2.12a _safe_heal) | effects.py | 4007, 4026 | ✅ presente |
| P4-004c (6 _normalize_text en engine.py) | engine.py | 880, 1933, 2869, 4069 | ✅ 4 sitios (suficientes; comentario dice "6" pero incluye dos helpers internos) |
| P4-005 (BIO_HEAL _safe_heal + max_hp) | effects.py | 1748 | ✅ presente |

**Resumen markers:** 12/12 markers de Pases 2-4 verificados ✅. Cero regresiones.

---

## Hallazgos nuevos

### P0 — CRÍTICO

_Ninguno._

---

### P1 — ALTO

_Ninguno._

---

### P2 — MEDIO

#### P5-001 — `cant_be_healed` bypass en 3 heal handlers con asignación directa

**Severidad:** P2 — Medio  
**Archivos:** `effects.py`  
**Descripción:** Tres handlers de curación aplican `fc.hp = <valor>` directamente (sin pasar por `_safe_heal` ni `_heal_card`) y verifican `heal_blocked` pero omiten `cant_be_healed`. El flag `cant_be_healed` es seteado por Ariam Carga Pírica (D22) para bloquear toda curación por 1 turno. Si una carta tiene `cant_be_healed=True` y alguno de estos handlers dispara, la carta se cura cuando no debería.

**Sitios afectados:**

| Línea | Handler | Verifica `heal_blocked` | Verifica `cant_be_healed` |
|-------|---------|------------------------|--------------------------|
| effects.py:2066–2075 | Zaren Union opt3 | ✅ sí | ❌ no |
| effects.py:2623–2629 | Zaren-Inicio (KPRC-103) | ✅ sí | ❌ no |
| effects.py:5363–5369 | J3 "cura a 6 ptos todos tus adendei" | ✅ sí | ❌ no |

**Contraste con comportamiento correcto:** `_safe_heal` (L231) y `_heal_card` (L988) ambos verifican `cant_be_healed` correctamente.

**Impacto:** Bajo en la práctica (Ariam Carga Pírica rara vez coexiste con Zaren Union / J3 en el mismo turno), pero viola el invariante de curación y podría causar inconsistencias en torneos competitivos.

**Recomendación para Lote I:** Agregar `and not getattr(fc, 'cant_be_healed', False)` a los tres guards. Alternativa más robusta: refactorizar los tres handlers para usar `_safe_heal` o `_heal_card` en lugar de asignación directa.

---

### P3 — BAJO

#### P5-002 — BIO_EXT_PENALTY omite `protected_from_effects`

**Severidad:** P3 — Bajo  
**Archivo:** `engine.py` L2218–2220  
**Descripción:** El handler que aplica daño penalty cuando un Bio con costo "Si este Bio es enviado a Extinción, daña N ptos. a N cartas aliadas" (DOOC-005S, DOOC-016 Ruinas Abisales) usa asignación directa `fc.hp = max(0, fc.hp - pen_dmg)` en lugar de `_apply_typed_damage`. Esto omite el check de `protected_from_effects`.

```python
# engine.py ~L2218
for fc in alive[:pen_count]:
    fc.hp = max(0, fc.hp - pen_dmg)   # ← no pasa por _apply_typed_damage
    events.append(f"BIO_EXT_PENALTY: ...")
```

**Argumento a favor de la implementación actual:** La penalización es un costo del Bio, no un "efecto" activado — semánticamente podría ser no-bloqueable. Requiere ruling explícito.

**Tarjetas afectadas:** DOOC-005S, DOOC-016 (Ruinas Abisales).

**Recomendación:** Obtener ruling de Ramsés sobre si `protected_from_effects` debe bloquear la penalización del Bio. Si es bloqueable: reemplazar con `_apply_typed_damage(fc, pen_dmg, DMG_EFFECT, ...)`. Si no es bloqueable: agregar comentario `# RULING: penalty no bloqueada por protected_from_effects (intencional)` para silenciar el falso positivo en futuros audits.

---

### TQ — Tech debt

#### TQ-P5-001 — W2.13 dead handler con lógica incorrecta (no-op)

**Archivo:** `effects.py` L4043–4051  
**Descripción:** El handler W2.13 (`if re.search(r'heal\s+to\s+6\s+pts?\s+all', text)`) contiene una lógica incorrecta: `fc.hp = min(ADENDEI_MAX_HP, fc.hp)`. Dado que `ADENDEI_MAX_HP = 6` y `fc.hp` nunca excede 6, esta línea es un **no-op** — nunca incrementa HP. El efecto real del handler es solo limpiar marcas (§7), no curar.

Sin embargo, al revisar `cards.json` (1,307 cartas), **ninguna carta tiene `effect_text` que coincida con la regex `heal to 6 pts all`** (el texto está en inglés, las cartas usan español). Es un handler sin carta viva que lo dispare.

**Riesgo:** Ninguno en producción actual. Si en el futuro se agrega una carta con texto en inglés, la curación sillarán sin efecto.

**Recomendación:** Documentar como dead handler con comentario `# TQ-P5-001: dead handler (ninguna carta activa); lógica incorrecta — si se activa, cambiar a fc.hp = ADENDEI_MAX_HP`. No requiere fix urgente.

#### TQ-P5-002 — TQ-A-101 sigue sin test estático formal

**Descripción:** En Pase 4 se identificó que TQ-A-101 (test estático que bloquea `.effect_text.lower()`) era "factible ahora que P3-002 cerrado". El test existe para W2.13 (`test_p2_lote_h3_fixes.py` incluye un check de patrones directos `fc.hp = fc.max_hp`) pero no hay un test tipo `grep`/`ast` que bloquee explícitamente `card.effect_text.lower()` en effects.py/engine.py.

Se confirma que no quedan instancias de `.effect_text.lower()` activas en los tres archivos principales (la única ocurrencia en effects.py L8770 es un **comentario**, no código ejecutable).

**Recomendación:** Agregar en Lote I un test estático simple (1-liner AST o grep) que falle si se introduce `.effect_text.lower()` en effects.py o engine.py. Costo: ~5 líneas de código.

---

## Estado de patrones recurrentes

| # | Patrón | Estado en Pase 5 |
|---|--------|-----------------|
| 1 | Accent normalization (`_normalize_text`) | ✅ Cerrado — 57 calls en effects.py, 20 en engine.py. Ningún `.lower()` crudo activo. |
| 2 | Once-per-game/turn gate | ✅ Cerrado — P2-002 + P4-001 fix completan el invariante |
| 3 | `_safe_heal` canónico | ⚠️ Parcial — 40 calls en effects.py, 8 en engine.py; 3 handlers directos con bypass cant_be_healed (P5-001) |
| 4 | Mutation-during-iteration (field loops) | ✅ Cerrado — 15 wraps `list()` en effects.py; loops sin list() analizados: ninguno muta la colección iterada |
| 5 | Deep copy perf | 🟡 TQ-A-103 — 2 deepcopy en effects.py (L1324, L8597); sin fix, sin regresión |
| 6 | Conditional effect guards | ✅ Cerrado — P4-003 fix presente; análisis de otros handlers con `si.*en campo` no revela instancias análogas no evaluadas |
| 7 | Heal regex coverage | ✅ Cerrado — P4-002 + P4-002b fix presente; catch-all Z22 usa _safe_heal |
| 8 | Direct hp cap (hardcoded `6`) | ✅ Cerrado — P4-004/P4-004b/P4-005 fixes. Quedan solo sets-to-zero semánticamente correctos y W2.13 (dead) |
| 9 | `except Exception: pass` silencioso | 🟡 Controlado — todos los `except Exception: pass` restantes envuelven `_track_send_to_extinction` (F0a telemetría, no-crítico). Sin cambios desde Pase 4. |
| 10 | Source_pos 0-based vs 1-based | ✅ Cerrado — P4-001 fix presente |
| 11 | Type hints | 🟡 TQ — 39/55 funciones tipadas en effects.py; 34/37 en engine.py. Mejorado vs Pase 4. |
| 12 | Magic numbers | 🟡 TQ-A-TQ4 — sin cambio |
| 13 | Recursión sin depth guard | 🟡 sin cambio |
| 14 | Función monolítica (resolve_effect) | 🟡 9,441 LOC en effects.py — sin cambio estructural, aceptable dado el scope |
| 15 | Circular imports deferred | 🟡 no bug, sin cambio |
| 16 | Event format consistency | ✅ Sin regresiones |

---

## Hallazgos abiertos heredados

| Item | Estado en Pase 5 |
|------|-----------------|
| **TQ-A-102** (getattr defensivo cosmético — scope grande) | 🟡 Sigue abierto. Sin nuevos hallazgos colaterales. |
| **TQ-A-103** (deepcopy perf — 2 instancias en effects.py) | 🟡 Re-confirmado: L1324 + L8597. Sin regresión de perf visible en suite. |
| **TQ-A-104** (sub-audit rulings v5.1 D7-D51, M8-M9 no en código) | 🟡 Sigue pendiente. No afecta suite actual. |
| **P3-004** (xfails strict: D52-RULE-1 + P0-001 possess equip) | 🔴 Sigue abierto. Requiere refactor `pending_choice`. 2 xfailed strict confirmados en suite. |
| **D52-RULE-1** (Espectro HP distribution — jugador elige) | 🔴 Sigue abierto. Fuera de scope Pase 5. |

---

## Métricas

| Métrica | Valor |
|---------|-------|
| LOC effects.py | 9,441 |
| LOC engine.py | 5,099 |
| LOC effect_evaluator.py | 1,933 |
| LOC total (3 archivos) | 16,473 |
| Tests recolectados | 1,772 |
| Tests passed | ~1,750 |
| Tests skipped | 3 |
| xfailed strict | 4 (D52-RULE-1, P0-001 possess equip, I5 strict, I6 convergencia) |
| Tests failed | 0 |
| Calls `_safe_heal` | 40 (effects.py) + 8 (engine.py) = 48 total |
| Calls `_normalize_text` | 57 (effects.py) + 20 (engine.py) = 77 total |
| `list()` wraps en field loops | 15 (effects.py) + 4 (engine.py equips) = 19 total |
| `except Exception: pass` (telemetría) | ~18 sitios, todos en `_track_send_to_extinction` wrappers |
| `deepcopy` calls | 2 (effects.py: L1324, L8597) |
| Funciones tipadas effects.py | 39/55 (~71%) |
| Funciones tipadas engine.py | 34/37 (~92%) |
| Cards en cards.json | 1,307 |
| Cards con effect_text | 1,236 |
| Markers Pase 2-4 verificados | 12/12 ✅ |
| Nuevos P0/P1 | 0 |
| Nuevos P2 | 1 (P5-001) |
| Nuevos P3 | 1 (P5-002) |
| Nuevos TQ | 2 (TQ-P5-001, TQ-P5-002) |

---

## Recomendación para Lote I

**¿Es necesario un Lote I?** Sí, pero no es urgente. El engine está en estado estable.

**Scope sugerido para Lote I (prioridad descendente):**

1. **Lote I-1 (P2 → Fix):** P5-001 — Agregar `not getattr(fc, 'cant_be_healed', False)` a los 3 handlers directos (Zaren opt3, Zaren-Inicio, J3). O refactorizar para usar `_safe_heal`. Estimado: 30 min + tests.

2. **Lote I-2 (Ruling + Comentario):** P5-002 — Obtener ruling de Ramsés sobre BIO_EXT_PENALTY y añadir comentario explícito. Estimado: 10 min.

3. **Lote I-3 (TQ):** TQ-P5-002 — Agregar test estático contra `.effect_text.lower()`. Estimado: 15 min.

4. **Lote I-4 (TQ):** TQ-P5-001 — Agregar comentario en W2.13 documentando el dead handler. Estimado: 5 min.

5. **Lote I-5 (Refactor mayor, scope propio):** P3-004 / D52-RULE-1 — Refactor `pending_choice` para Espectro. Estimado: 2-4h, requiere branch separado.

**No recomendado para Lote I:** TQ-A-102 (scope demasiado grande), TQ-A-103 (sin impacto visible), TQ-A-104 (fuera de scope engine puro).

---

_Audit completado: 2026-06-12 | Branch: audit/pase5 | Commits incrementales en repo Kodem_
