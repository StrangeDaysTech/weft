---
id: AILOG-2026-08-05-001
title: "y-crdt#639 mergeado — reconciliación del estado de R6 en los docs vivos y en FU-015"
status: accepted
created: 2026-08-05
agent: claude-opus-5
confidence: high
review_required: false
risk_level: low
eu_ai_act_risk: not_applicable
nist_genai_risks: []
iso_42001_clause: []
observability_scope: none
tags: [r6, upstream, y-crdt, follow-ups, seguridad, docs, charter-08]
related: [AILOG-2026-07-14-002, AIDEC-2026-07-14-001, AILOG-2026-07-10-001]
---

# AILOG: y-crdt#639 mergeado — reconciliación del estado de R6

## Summary

El PR upstream **`y-crdt/y-crdt#639`** (entregable (a) de CHARTER-08, endurecimiento del decoder de
`yrs` contra amplificación de asignación) **se mergeó el 2026-08-05 10:51 UTC**. El repo describía su
estado como «aprobado / sigue abierto» en cinco sitios vivos; este AILOG los reconcilia.

**Nada de código cambia**: el pin `yrs = "=0.27.2"` se queda donde está. El merge **no** dispara
FU-015, porque su trigger es «se mergee **y publique**» y crates.io sigue en `yrs 0.27.3` (13-jul),
anterior al merge. El follow-up pasa de «bloqueado por revisión upstream» a «esperando release», sin
cambiar de status.

## Context

Datos verificados contra la API de GitHub y el `raw` de `main`, no contra la memoria del agente:

- Merge commit `3074c84d`; nuestro commit `2ee533eb` entró **intacto** — ningún cambio pedido desde el
  APPROVED de Horusiath del 15-jul (21 días de latencia entre aprobación y merge).
- 4 archivos, 5 sitios, +105/−6: `any.rs`, `id_set.rs`, `state_vector.rs`, `sync/awareness.rs`.
- `curl` a `crates.io/api/v1/crates/yrs` → `updated_at: 2026-07-13` → **sin release** que lo contenga.

Un segundo hecho apareció en la revisión: **`y-crdt#644`** (abierto
por un tercero el 04-ago) fue marcado por el maintainer un minuto después del merge con *«#639 seems to
cover the same issue»*. Es cierto **a medias**:

- `any.rs` casos 117/118 → duplicado exacto de lo que acaba de entrar (mismo `try_reserve`).
- Los dos `from_utf8_unchecked` (`encoding/read.rs:137`, `updates/decoder.rs:486`) → **#639 no los
  toca y siguen vivos en `main`** (verificado leyendo el raw post-merge).

Y son una **clase distinta**: no un fallo de asignación sino UB / abort no-desenrollable. El
`catch_unwind` de cada entrada del shim — Principio I de la constitución — es estructuralmente ciego a
esa clase, igual que lo era a `handle_alloc_error`. Si #644 se cierra en bloque como duplicado, la
mitad del UTF-8 se va con él.

## Actions Performed

1. **Reconciliación del estado en los cinco sitios vivos** («aprobado» → «mergeado el 2026-08-05, sin
   publicar; crates.io en 0.27.3»). Cambio mínimo: solo donde la afirmación pasó a ser **falsa**.
2. **`FU-015` vía CLI** (`straymark followups verify` + `note`, nunca a mano — §13):
   - **Premisa re-registrada y `Verified-at: 2026-08-05`**. La premisa original arrastraba una parte
     **muerta desde el día 1** — «revertir el fork `StrangeDaysTech/y-crdt`» — cuando el repo **nunca
     consumió ese fork**: `native/**/Cargo.toml` pide `yrs` de crates.io, sin `[patch.crates-io]` ni
     dependencias git. La premisa nueva nombra los **3 sitios reales** del bump
     (`weft-yrs-ffi/Cargo.toml:17,21` + `fuzz/Cargo.toml:12`) y exige **probar** el fix
     (`cargo +nightly fuzz run -s none export_since` → RSS acotado), no asumirlo.
   - **Status sigue `open`.** No hay release que adoptar.
3. **Comentario publicado en `y-crdt#644`**
   ([issuecomment-5199361207](https://github.com/y-crdt/y-crdt/pull/644#issuecomment-5199361207),
   2026-08-06 01:30 UTC, cuenta `montfort`). Acota qué cubre #639 y qué no, con las dos líneas de
   `main` citadas, para que la decisión sobre #644 se tome con el alcance real. **La premisa se
   re-verificó contra `main` justo antes de publicar** (`read.rs:137` y `decoder.rs:486` seguían
   intactas; #644 abierto, con el comentario del maintainer como única réplica). El borrador de
   trabajo se descartó tras publicar — el texto canónico es el propio comentario de GitHub, enlazado
   arriba; no se deja copia en el repo.

## Modified Files

| File | Lines Changed (+/-) | Change Description |
|------|--------------------|--------------------|
| `docs/architecture.md` | +6/−2 | §Known limits, R6: «submitted upstream, approved» → merged 2026-08-05, pendiente de release |
| `GOVERNANCE.md` | +5/−2 | §Security, caveat R6: el fix canónico upstream está mergeado, no publicado |
| `specs/001-weft-crdt-versioning/quickstart.md` | +2/−1 | Fila «Fuzzing» de la tabla de gates |
| `specs/001-weft-crdt-versioning/checklists/requirements.md` | +2/−1 | Ítem Fuzzing (P-I/P-II) |
| `.github/workflows/ci.yml` | +7/−2 | Comentario de bloque del job `fuzz`: por qué el trato informativo **sigue** vigente pese al merge (pin `=0.27.2`, sin release) |
| `.straymark/follow-ups-backlog.md` | +4/−1 | FU-015: premisa corregida, `Verified-at`, anotación del movimiento (escrito por el CLI) |

**Deliberadamente sin tocar**: los strings `::warning` del job `fuzz` — siguen siendo ciertos, porque el
fix no está en nuestro pin y la adopción sigue siendo FU-015. Tampoco `native/**` ni ningún `Cargo.toml`.
Tampoco el registro histórico (`.straymark/charters/12-*.md:75` dice «#639 sigue abierto» y era cierto
al emitirse; los AILOG/AIDEC previos, igual).

## Decisions Made

Ninguna arquitectónica — no procede AIDEC. Dos decisiones de alcance, ambas del operador:

1. **No bumpear.** Sin release publicado no hay nada que adoptar, y el valor de FU-015 está en
   **probar** el fix con el fuzz, cosa imposible hoy.
2. **No registrar follow-up propio para la clase UTF-8; sí plantearla upstream.** Queda anotada en
   FU-015 y argumentada en el hilo de #644, donde el fix ya existe con tests de un tercero — abrir
   entrada propia duplicaría trabajo ajeno. Consecuencia asumida: **el desenlace depende del
   maintainer**. Si #644 muere sin merge y esos dos sitios se quedan en `main`, procede reabrir la
   decisión (entrada propia y/o PR).

## Impact

- **Functionality**: ninguna. Cero cambios de código o de dependencias.
- **Performance**: N/A.
- **Security**: la postura declarada deja de estar desfasada respecto a upstream, y el caveat público de
  `GOVERNANCE.md` §Security gana precisión (mergeado ≠ disponible). La exposición real **no cambia**:
  el pin sigue en `=0.27.2`, y las mitigaciones del relay (cap de tamaño + límites por conexión,
  FU-002) siguen siendo la defensa efectiva. Queda **documentada** una segunda clase, hermana de R6:
  UB por UTF-8 no validado, igualmente opaca a `catch_unwind`.
- **Privacy**: N/A.
- **Environmental**: N/A.

## Verification

- [x] Code compiles without errors — sin cambios de código; `ci.yml` sigue parseando como YAML válido
- [x] Tests pass — N/A (sin cambios de código); `git diff` limpio en `native/**` y en los `Cargo.toml`
- [x] Manual review performed — cada afirmación contrastada contra la API de GitHub, `crates.io` y el
      `raw` de `main`; `straymark followups status` sigue en **1 open / 20 total**
- [ ] Security scan passed — N/A (`risk_level: low`)
- [ ] Privacy review completed — N/A

## Additional Notes

**Lección que se repite** (cf. AIDEC-2026-07-18-001, «un follow-up es una hipótesis fechada que
decae»): FU-015 llevaba 22 días pidiendo revertir un fork que nunca se usó. La premisa era falsa **desde
que se escribió**, no se pudrió con el tiempo — y solo se detectó al ir a ejecutar el follow-up, que es
donde verificar cuesta casi nada. Es el mismo patrón que desmontó FU-016/017/018/019/020 en el vaciado
del backlog.

**Disparador pendiente de FU-015**: cuando `yrs 0.27.4`/`0.28` aparezca en crates.io — bump de los 3
pins, `cargo +nightly fuzz run -s none export_since` (que **prueba** el fix, RSS acotado) y revisar si
los `::warning` del job `fuzz` pueden endurecerse a rojo.

---

<!-- Template: StrayMark | https://strangedays.tech -->
