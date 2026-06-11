# KÓDEM TCG ENGINE AUDIT — PASE 1: FUNDACIONALES
**Fecha:** 2026-06-11  
**Auditor:** Fable 5 (claude-fable-5 / Claude 3.7 Sonnet, Azure Foundry)  
**Preparado por:** Logos sub-agente `engine-audit-pase1`  
**Scope:** 75 commits (+6355/-785 líneas) en api/kodem_engine/ — engine.py, types.py, condition_evaluator.py  
**Tokens:** in=120,657 / out≈38,000 (3 llamadas streaming)  
**Suite en producción:** 455+106=561 tests passing en codice-kodem.vercel.app

---

## HALLAZGOS

### P0 — CRÍTICO (producción bloqueada / corrupción de estado)

**P0-001 — Duplicación de equips en zona al poseer: carta en `extinction` Y en `espectro.equips` simultáneamente**
- **Archivo:Líneas:** engine.py, handler `possess` (~3870-3930 post-diff)
- **Descripción:** En el path normal (sin Tlahuelpuchi), los equips del Adendei poseído se envían a `player.extinction` **y además** se transfieren al Espectro vía `espectro.equips.extend(target.equips)`. La misma carta existe en dos zonas. Cuando el Espectro muere, `_sweep_dead` ejecuta `ext_owner.extinction.extend(fc.equips)` → los equips se cuentan **dos veces** en Extinción, inflando el tracker de victoria (VICTORY_THRESHOLD=10). El comentario de KOD-034 reconoce explícitamente el problema para el path Tlahuelpuchi («Duplicarlos en out_of_game rompe I3 con extras») pero el path normal quedó con la duplicación. Es corrupción de estado que altera resultados de partidas (victorias prematuras). Técnicamente pre-existente, pero los commits KOD-034/KOD-035/KOD-037 razonaron sobre I3 sin cerrarlo, y el nuevo `_check_victory` inmediato post-POSSESS (KOD-035) hace el doble conteo *más* probable de declarar victoria errónea.
- **Evidencia del diff:**
```python
else:
    # Send target Adendei to Extinction (with its equips)
    player.extinction.append(target.folio)
    player.extinction.extend(target.equips)

# Espectro now possesses the target card
espectro.possessed_folio = target.folio
...
# Transfer equips from target to Espectro
espectro.equips.extend(target.equips)
```
y en DEATH-Espectro:
```python
ext_owner.extinction.append(fc.folio)
ext_owner.extinction.extend(fc.equips)   # ← segunda copia de los mismos equips
```
- **Fix sugerido:** En el path normal de possess, elegir UNA semántica: o los equips van a Extinción (entonces NO hacer `espectro.equips.extend`), o se transfieren al Espectro (entonces NO hacer `extinction.extend`). Según p14/b16, el sacrificio envía la carta con sus equips → eliminar el `espectro.equips.extend(target.equips)` del path normal y mantenerlo solo en el path Tlahuelpuchi.
- **Test:** `test_possess_equipped_adendei_no_equip_duplication` — assert: tras possess + muerte del Espectro, `extinction.count(equip_folio) == 1` y conservación I3 total exacta.

---

### P1 — ALTO (bug reproducible que afecta resultado de partidas)

**P1-001 — Regresión de acentos F0a v6.1: literales colapsados a forma plana comparados contra strings que solo pasaron por `.lower()`**
- **Archivo:Líneas:** engine.py — 3 sitios: (a) post-attack costs ~3049, (b) defensive AR window ~2482, (c) Eixen Pírico shield ~880
- **Descripción:** El auto-rewriter (script 15) colapsó literales con tilde a forma plana asumiendo input normalizado, pero estos 3 sitios construyen el haystack con `.lower()` (no `_norm()`), que **no quita tildes**:
  - (a) `cost_texts_to_check.append(eq_card.cost_text.lower())` + `if 'despues de atacar' in ct_post:` — antes era `'después de atacar' in ct_post or 'despues...'`. Cartas con texto acentuado («después de atacar, desciende» — Jokokan P2, etc.) **dejan de pagar su costo post-ataque**.
  - (b) `'desvia' in (card.effect_text or '').lower()` — antes `'desvía'`. La ventana de Activa-Rápida defensiva ya no se abre para cartas cuyo texto dice «desvía».
  - (c) `if 'piric' in (card_data.energy or '').lower() or 'piric' in (...).lower():` — ambos lados del `or` quedaron **idénticos**; la variante acentuada `'píric'` desapareció.
- **Evidencia del diff:**
```python
-                    if 'después de atacar' in ct_post or 'despues de atacar' in ct_post:
+                    if 'despues de atacar' in ct_post:
...
-                    ('desvía' in (card.effect_text or '').lower() or ...)
+                    ('desvia' in (card.effect_text or '').lower() or ...)
...
+                    if 'piric' in (card_data.energy or '').lower() or 'piric' in (card_data.energy or '').lower():
```
- **Fix sugerido:** Reemplazar `.lower()` por `_norm()` en los 3 sitios. Añadir lint/audit rule: ningún literal de-acentuado puede compararse contra un haystack `.lower()`.
- **Test:** `test_post_attack_cost_fires_with_accented_despues`; `test_defensive_ar_window_opens_on_desvia_accented`; `test_pirico_shield_matches_accented_energy`.

**P1-002 — GAP-7 (p32/b09) invertido: `rest_update_blocked` / `cant_update_rests_next_eot` saltan también la ASIGNACIÓN de descansos post-ataque → la restricción se convierte en buff**
- **Archivo:Líneas:** engine.py `_end_of_turn` PASS 2 (~4329-4345)
- **Descripción:** «No puede actualizar descansos» significa no *reducir* descansos en Fin de Turno. La implementación pone los dos flags al inicio de la cadena `if/elif`, ANTES del branch `elif fc.attacked_this_turn:` que asigna los descansos del stat al atacante. Resultado: una carta bloqueada (o todas las cartas del rival cuando Ungan arma `cant_update_rests_next_eot`) que ataca **nunca entra en descanso** y puede atacar todos los turnos sin penalización. Ungan («tu rival no puede actualizar descansos durante su siguiente turno») le regala al rival ataques gratis — exactamente lo contrario al ruling.
- **Evidencia del diff:**
```python
if getattr(fc, 'rest_update_blocked', False):
    pass  # skip rest update for this card
elif getattr(player, 'cant_update_rests_next_eot', False):
    pass  # skip rest update for all cards of this player
elif fc.attacked_this_turn:
    # Card attacked → enter stat rests ...
```
- **Fix sugerido:** Reordenar: evaluar primero `fc.attacked_this_turn` (asignar rests siempre), aplicar los flags de bloqueo **solo** al branch de decremento (`else: fc.rests = max(0, fc.rests - 1)` → skip).
- **Test:** `test_gap7_blocked_attacker_still_enters_rests`; `test_ungan_does_not_grant_rival_free_attacks`.

**P1-003 — Mixtla Recarga permite "segundo ataque" en el turno de Vínculo Odémico**
- **Archivo:Líneas:** engine.py `get_legal_actions` bloque Mixtla (~1475-1520) + `apply_action` `_mixtla_second` (~2275)
- **Descripción:** El handler de `vinculo` setea `player.attacker_this_turn = action.pos` Y `fc.attacked_this_turn = True` en la carta vinculada para bloquear ataques. El bloque Mixtla corre fuera de `if not already_acted:` y solo verifica `already_acted`, `attacked_this_turn`, Catrín dmg≤2 y Mixtla revelada — **no verifica `player.used_vinculo_this_turn`**. Un Catrín dmg≤2 vinculado con Mixtla en campo recibe acciones de ataque en el turno de Vínculo, violando la regla.
- **Evidencia del diff:**
```python
if already_acted and player.attacker_this_turn != 'protector':
    mixtla_active = any(...)
    if mixtla_active:
        for fc in player.field:
            ...
            if not fc.attacked_this_turn:
                continue   # ← vinculo setea attacked_this_turn=True → pasa el filtro
```
- **Fix sugerido:** Añadir `and not player.used_vinculo_this_turn` al gate del bloque.
- **Test:** `test_mixtla_no_second_attack_on_vinculo_turn`.

---

### P2 — MEDIO (bug edge-case o regresión parcial)

**P2-001 — D19/KOD-040 aplicado solo en un path: BIO_DESTRUCT no reduce -1 descanso al Protector**
- **Archivo:Líneas:** engine.py `_resolve_bio_continuous` (~4079-4087)
- **Descripción:** KOD-040 agregó el -1 rest al Protector en `send_bio_to_extinction`, pero el path BIO_DESTRUCT (auto-destrucción) solo decrementa cartas de campo. Misma regla, dos comportamientos.
- **Fix:** Extraer helper `_bio_extinction_rest_tick(s, pk)` usado por ambos paths.
- **Test:** `test_bio_destruct_reduces_protector_rest` — BIO_DESTRUCT con protector rests=2 → rests=1.

**P2-002 — GAP-4: doble-enqueue de "descanso adicional" (path de ataque + branch EOT 'al final del turno')**
- **Archivo:Líneas:** engine.py attack handler (~2395-2420) y `_end_of_turn` EOT loop (~4258-4290)
- **Descripción:** Una carta con effect_text «si esta carta ataca, recibe 1 descanso adicional al final del turno» se encola en el attack handler Y otra vez en el branch `'al final del turno'`. Con base_rests=0, resultado es 2 descansos en vez de 1.
- **Fix:** Deduplicar — excluir patrón `si esta carta ataca` en el branch EOT, o usar `(folio,pos,kind)` único por turno.
- **Test:** `test_gap4_rest_adicional_enqueued_once_per_attack`.

**P2-003 — GAP-4: condiciones `if_attacked`/`if_attacked_or_activa` se evalúan DESPUÉS del reset de flags → plumbing permanentemente roto**
- **Archivo:Líneas:** engine.py `_resolve_eot_costs` (~4150-4170); call site post-PASS 2 (~4425)
- **Descripción:** `_resolve_eot_costs` se invoca después de PASS 2 que ya reseteó `attacked_this_turn=False`. Cualquier costo encolado con condición `if_attacked*` se saltará siempre. El docstring dice «Called at the START of _end_of_turn» — falso.
- **Fix:** Evaluar condición en enqueue-time (snapshot bool) o mover reset de flags después de `_resolve_eot_costs`.
- **Test:** `test_gap4_if_attacked_condition_resolves_for_attacker`.

**P2-004 — `_resolve_eot_costs`: cap de descansos de Protector inconsistente (`PROTECTOR_RESTS + 3` = 6 vs 3 en el resto del engine)**
- **Archivo:Líneas:** engine.py ~4180
- **Evidencia:** `prot.rests = min(prot.rests + amount, PROTECTOR_RESTS + 3)` vs Iceberg path: `min(PROTECTOR_RESTS, ...)`.
- **Fix:** Usar `PROTECTOR_RESTS` como cap consistente.
- **Test:** `test_eot_cost_protector_rest_capped_at_3`.

**P2-005 — Marok (KPRC-062): `took_damage_this_turn` solo se setea en daño de ataque; daño por efecto/veneno/costo no cuenta**
- **Archivo:Líneas:** engine.py attack handler (~2750, ~2776); `_end_of_turn` no instrumenta POISON_TICK
- **Descripción:** Condición de Marok (+2 dmg si rival no recibió daño turno anterior) devuelve falso-positivo cuando el rival solo recibió daño por efectos, veneno o costos diferidos.
- **Fix:** Centralizar set del flag dentro de `_apply_typed_damage`/`_apply_typed_damage_protector` cuando dealt>0.
- **Test:** `test_marok_no_bonus_when_opponent_took_poison_damage_prev_turn`.

**P2-006 — DEADLOCK_POSSESS_RELEASE: guard `if pf not in player.extinction` pierde la carta cuando existe otra copia del mismo folio en Extinción**
- **Archivo:Líneas:** engine.py `_end_of_turn` deadlock reset (~4470-4485)
- **Descripción:** Las zonas son multisets. Si ya existe copia de `pf` en extinction, `out_of_game.remove(pf)` ocurre pero NO se appendea → la carta se evapora (violación I3).
- **Evidencia:**
```python
if pf in player.out_of_game:
    player.out_of_game.remove(pf)
if pf not in player.extinction:
    player.extinction.append(pf)   # ← condición incorrecta
```
- **Fix:** Si se removió de out_of_game, append incondicional a extinction.
- **Test:** `test_deadlock_release_with_duplicate_folio_in_extinction_conserves_cards` (I3 estricto).

**P2-007 — Leak de tercia en `replace_choice` cuando `chosen` es vacío: clear crudo sin `_clear_pending_replacement`**
- **Archivo:Líneas:** engine.py `replace_choice` handler (~2222)
- **Descripción:** F1-002 introdujo `_clear_pending_replacement` para devolver tercia antes de limpiar, pero este path sigue haciendo `s.pending_replacement = None` directo. Si `chosen` llega vacío con tercia no vacía, las 3 cartas desaparecen del juego.
- **Fix:** Sustituir `s.pending_replacement = None` por `_clear_pending_replacement(s)`.
- **Test:** `test_replace_choice_empty_chosen_returns_tercia_to_mazo`.

**P2-008 — Ariam Carga Pírica (PR-C1): `cant_be_healed` expira en el MISMO EOT en que fue infligido → duración efectiva ≈ 0 turnos del rival**
- **Archivo:Líneas:** engine.py `_end_of_turn` PASS 2 (~4380-4388)
- **Descripción:** El bloque de expiración corre para ambos jugadores en cada EOT. El flag se setea durante el ataque del turno N y se limpia al final del turno N. El rival nunca sufre la restricción durante su propio turno.
- **Fix:** Implementar `no_heal_expires_turn = s.turn + 2` o gatear la expiración a `is_active and turno > turno_de_infliction`.
- **Test:** `test_inflicted_no_heal_persists_through_rival_turn`.

**P2-009 — Ozet heal (PR-C3) bypassa `_safe_heal`: ignora `heal_blocked` (Hypex), Zilit `scale_on_heal`, tracking F0a**
- **Archivo:Líneas:** engine.py post-attack Ozet block (~2845-2875)
- **Descripción:** El heal hace `target.hp = min(target.hp + heal_amt, target.max_hp)` directo. Una carta con Hypex (`heal_blocked=True`) puede ser curada por Ozet; Zilit no escala; el tracker F0a `curar` no registra el fire.
- **Fix:** Rutear por `_safe_heal(target, heal_amt, state=s, ...)`.
- **Test:** `test_ozet_heal_respects_heal_blocked`; `test_ozet_heal_triggers_zilit_scale_on_heal`.

**P2-010 — `_is_tlahuelpuchi_active`: folio fantasma FYTE-023 + predicado con 4 problemas**
- **Archivo:Líneas:** engine.py ~416-445
- **Descripción:** 4 problemas:
  1. `_TLAHUELPUCHI_FOLIOS = frozenset({"FYTE-007R", "FYTE-023"})` — FYTE-023 no es Tlahuelpuchi. Cualquier mazo con FYTE-023 como Protector activa silenciosamente el skip de sacrificio de Espectros.
  2. `rests == 0` puede ser demasiado estricto o laxo según la regla (presencia vs capacidad de acción) — sin documentar la elección.
  3. No considera posesión: si Tlahuelpuchi es poseído, `player.protector` apunta al objeto y el predicado devuelve `True` aunque el jugador ya no lo controle.
  4. `getattr` defensivo enmascara typos de schema.
- **Fix:** Reducir a `{"FYTE-007R"}`. Agregar guard `not prot.possessed_folio`.
- **Test:** `test_fyte023_protector_does_not_activate_tlahuelpuchi_passive`; `test_tlahuelpuchi_possessed_does_not_grant_espectro_skip`.

---

### 🟡 BAJO — tech debt

- **TQ-001** — `give_rests_by_effect` y `give_protector_rests_by_effect` siguen declaradas. Los cleanups eliminaron otros zombie flags pero no estas dos. Código muerto con semántica anti-D6 es una mina. Eliminar o marcar `@deprecated`.

- **TQ-002** — `_norm()` introducido pero adopción inconsistente: varios call-sites siguen usando `.lower()` pelado. Unificar y prohibir `.lower()` directo vía lint rule (relacionado con P1-001).

- **TQ-003** — `from .effects import _is_optional_pasiva as _canonical`: import de símbolo privado con riesgo de circular import si `effects` importa de `engine` en el futuro. Promover a módulo de predicados compartido.

- **TQ-004** — Wrapper `_track_mechanic` redundante frente a `state.track_mechanic`. Dos puntos de entrada = riesgo de doble conteo. Consolidar en uno.

- **TQ-005** — Folios hardcodeados en `frozenset` dentro del engine. Las identidades de carta deberían vivir en datos (flags/keywords), no en magic strings del motor.

- **TQ-006** — `getattr(player, "protector", None)` defensivo disperso indica modelo `Player` extendido orgánicamente sin garantías de esquema. `out_of_game` fue agregado en `177bb05` sin freezar el dataclass. Migrar a dataclass con `slots=True` o Pydantic `extra="forbid"`. Agregar test de esquema de zonas.

---

## ESTADO DE HALLAZGOS PREVIOS

| Hallazgo | Estado | Evidencia / Notas |
|----------|--------|-------------------|
| H1 (Espectros→extinction) | **PARCIAL** | Commits `383efee`+`4b4edf9`+`d39ca57`: POSSESS envía `target.folio` y equips a `extinction`; DEATH-Espectro envía Espectro + poseído correctamente. Conteo principal corregido, **pero** la corrección introdujo P0-001 (duplicación de equips en extinction) — regresión nueva. No cerrar hasta resolver P0-001. |
| H2 (Fuera del Juego) | **CERRADO** | Commit `177bb05`: `out_of_game: list[str]` agregado a `Player`, handler Quam implementado, refill desde out_of_game al vaciar mazo implementado. Nota: arrastra TQ-006 de tipado. |
| H3 (give_rests_by_effect) | **ABIERTO** | Ningún commit de los 75 toca la función. Permanece sin cambios. Sin avance. |
| H5 (subtypes) | **ABIERTO** | diff de types.py no muestra migración de `subtype: Optional[str]` a `subtypes: list`. Sin avance. |
| H6 (validate_deck) | **ABIERTO** | Cero menciones a `validate_deck` en el commit-log completo. Sin avance. |

---

## RESUMEN EJECUTIVO

- **P0:** 1 hallazgo  
- **P1:** 3 hallazgos  
- **P2:** 10 hallazgos  
- **🟡/TQ:** 6 hallazgos  
- **Total:** 20 hallazgos  
- **Evaluación de riesgo para producción:** **ALTO**

**Hallazgo más urgente:** P0-001 — Duplicación de equips en extinction tras POSSESS corrompe conteo de zona y es una regresión introducida al cerrar H1.

**Regresiones de auditoría anterior sin cerrar:** H1 (parcial — nuevos bugs), H3, H5, H6.

**Observación:** El equipo corrige hallazgos con parches puntuales que introducen regresiones colaterales (P0-001, P1-001), síntoma de ausencia de tests de regresión sobre invariantes de zona y de un modelo de tipos no congelado.

---

*Auditoría completada 2026-06-11. Engine no modificado. Modo solo-lectura confirmado.*
