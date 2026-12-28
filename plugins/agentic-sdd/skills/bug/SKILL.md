---
name: bug
description: Investiga un bug a partir de un input (mensaje de error, stack trace, log, captura, "X no funciona cuando Y") recorriendo el sistema hasta encontrar la causa raíz con evidencia, y propone soluciones rankeadas con su riesgo. Solo lectura. Usar cuando el usuario reporta un bug, un error en producción, un test que falla o dice "encontrá por qué pasa esto".
argument-hint: "<error, stack trace, log o descripción del síntoma>"
---

# /agentic-sdd:bug — del síntoma a la causa raíz y al fix

Objetivo: minimizar el tiempo entre "tengo un síntoma" y "sé dónde está, por qué pasa y cómo arreglarlo". Investigar es solo lectura; arreglar es otro paso que el dueño aprueba.

## Pasos

1. **Parsear el input.** Extraer lo concreto: mensaje exacto, código de error, stack trace, endpoint/pantalla, ids, timestamps, versión/entorno, y qué se esperaba vs. qué pasó. Si falta un dato que cambia la investigación (¿en qué entorno? ¿desde cuándo?), preguntar **una sola vez**; si no, seguir con lo que hay y declarar los supuestos.
2. **Ubicar el repo y el contexto.** Si hay `manifest.yaml`, usarlo para mapear síntoma → repo(s) por `responsibility` y `domains`, y leer las notas `docs/repos|domains|contracts|providers` relevantes, la `constitution` y los ADRs `Accepted` que toquen la zona (un comportamiento "raro" suele ser una decisión documentada). Sin manifest, inferir del código.
3. **Buscar desde el síntoma hacia atrás** (en paralelo cuando sean independientes):
   - Grep del mensaje de error / símbolo del stack trace → punto de origen.
   - Seguir el flujo de datos desde la entrada hasta ese punto; si el bug cruza repos, mirar el contrato entre ellos (`docs/contracts/`) y ambos lados.
   - `git log -S'<símbolo>'` / `git log -p -- <archivo>` / `git blame` sobre las líneas sospechosas: ¿qué cambió y cuándo? Si fue una regresión, acotar el commit/PR que la introdujo (`git bisect` solo si es barato y el repo tiene un test que lo detecta; proponerlo, no correrlo sin OK).
   - PRs/issues relacionados (`gh pr list --search`, `gh issue list --search`) para ver si ya se reportó o se tocó la zona.
   - Config, variables de entorno, flags y versiones de dependencias, si el síntoma es de un solo entorno.
4. **Reproducir** lo más barato posible: un test existente que lo cubra, un test mínimo nuevo **descrito** (no escrito) o los comandos exactos. Si correrlo toca infraestructura real o datos de producción, no correrlo: pedirle al dueño el log o la salida. Un bug sin repro se informa como hipótesis, no como causa.
5. **Formular hipótesis y descartarlas con evidencia**, no por intuición. Para cada una: qué la confirmaría o refutaría y qué archivo:línea lo muestra. Quedarse con la causa raíz, no con el primer lugar donde explota (distinguir *dónde falla* de *por qué falla*).
6. **Proponer soluciones** (1 a 3), rankeadas:
   - Qué cambia (archivo:línea, descripción concreta), por qué corrige la causa raíz y no solo el síntoma.
   - Riesgo y radio de impacto: qué más usa ese código, qué contrato o ADR toca, si requiere migración o deploy coordinado entre repos.
   - Cómo verificarlo: el test que debería fallar antes y pasar después.
   - Si es un workaround/mitigación, decirlo y qué deuda deja.
7. **Reportar corto** con este formato:
   - **Resumen** (1–2 líneas): qué pasa y por qué.
   - **Causa raíz** con evidencia (`archivo:línea`, commit/PR que la introdujo si aplica) y nivel de confianza: *confirmada* (reproducida), *probable* (evidencia sólida, sin repro) o *hipótesis*.
   - **Alcance**: otros lugares o usuarios afectados por la misma causa.
   - **Soluciones** rankeadas, con recomendación.
   - **Qué no pude verificar** y cómo cerrarlo (log que falta, acceso, entorno).
   - **Siguiente paso**: según el tamaño, proponer el camino y esperar OK.
     - Fix chico y acotado a un repo → implementarlo en una rama con el test de regresión, pasando el `gate` del repo.
     - Fix que cambia comportamiento, contrato o decisión → `/agentic-sdd:feature`.
     - Fix en infra/producción → `devops-agent`, con el runbook de rollback a mano.

## Reglas
- Solo lectura durante la investigación: no editar, commitear, pushear ni correr nada contra producción. El fix se hace después, con aprobación explícita y siguiendo las reglas de ramas/PR del proyecto.
- No declarar "causa raíz" sin evidencia citada (archivo:línea, log, commit). Decir el nivel de confianza siempre.
- No ampliar el alcance: si en el camino aparecen otros problemas, listarlos aparte, no mezclarlos con este bug.
- No pegar secretos, tokens ni datos de clientes en el reporte; si aparecen en el input, referirse a ellos sin copiarlos.
- Si el bug resulta ser comportamiento documentado (ADR/spec), decirlo y citar la fuente en vez de "arreglarlo".
