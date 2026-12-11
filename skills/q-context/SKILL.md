---
name: q-context
description: 'Contexto del entorno y parámetros del equipo para los agentes de Agente Q (microservicios Java existentes): base de datos compartida, repositorio de esquemas, ramas, commits, build, datos sensibles y rutas de documentos. Úsala al inicio de cualquier diagnóstico, análisis de impacto, o implementación en un microservicio.'
user-invocable: false
---

# Contexto del entorno — Agente Q

Versión del kit: **1.0.0**

Este archivo es la **única fuente** del contexto del entorno. Si el kit se usa en otro equipo u organización, solo se ajusta la sección "Parámetros del entorno"; los agentes no se modifican.

## Parámetros del entorno

| Parámetro | Valor |
|---|---|
| Lenguaje y frameworks | Java, Spring Boot o Quarkus |
| Industria | Servicios financieros (entorno regulado) |
| Nube | Azure |
| Patrón de datos | Base de datos compartida (database shared) |
| Esquemas de base de datos | En un repositorio aparte (no en el microservicio) |
| Gestor de historias | Jira (ID con formato `PROYECTO-123`) |
| Formato de rama de trabajo | `feature/<ID-JIRA>` |
| Política de rama base | **Siempre se pregunta al usuario** al iniciar una historia, sugiriendo `develop` si existe (local o remota) y mostrando las demás candidatas. Nunca la elige un agente |
| Inicio de una historia | La rama `feature/<ID-JIRA>` y el registro de la historia (`story.md`) los prepara **q-init** antes de cualquier diagnóstico o análisis. Si la rama ya existe, se retoma la historia |
| Diagnóstico | Se actualiza en cada historia contra el código actual de la rama de trabajo |
| Ramas base candidatas (en orden de preferencia) | `develop`, `development`, `dev`, rama por defecto del remoto |
| Ramas protegidas (nunca modificar) | `main`, `master`, `develop`, `development`, `dev`, `release/*`, `hotfix/*` |
| Convención de commit (si el repositorio no tiene otra) | `feat(<ID-JIRA>): <descripción corta>` |
| Comando de build Maven | `./mvnw clean verify` (Windows: `mvnw.cmd clean verify`) |
| Comando de build Gradle | `./gradlew clean build` (Windows: `gradlew.bat clean build`) |
| Máximo de intentos de corrección de build | 3 |
| Formato de TODO | `// TODO [<ID-JIRA>]: <qué falta y qué se necesita>` |
| Cambios sin confirmar al iniciar una historia | Si solo están en `docs/ai/` (documentos de Agente Q), se llevan a la rama de trabajo sin preguntar. Si hay cambios en otros archivos, q-init se detiene: el usuario debe resolverlos antes de seguir |
| Push | **Nunca** lo hace un agente: lo hace la persona después de revisar |
| Comandos de Git | Siempre **no interactivos** (ver "Comandos de Git no interactivos") |
| Log de ejecución | `docs/ai/log.md`, local: **nunca se incluye en un commit** (ver "Log de ejecución") |

## Comandos de Git no interactivos
Un subagente no puede responder preguntas de la terminal: un comando que espera una tecla o una contraseña se queda colgado. Por eso, todo agente que ejecute Git cumple estas reglas:
- **Sin paginador**: usa siempre `git --no-pager <comando>` (por ejemplo `git --no-pager branch -a`, `git --no-pager log -1 --oneline`).
- **Sin pedir credenciales**: en los comandos que usan la red (`fetch`, `pull`) agrega `-c credential.interactive=never` y define la variable de entorno `GIT_TERMINAL_PROMPT=0` con la sintaxis de la terminal (PowerShell: `$env:GIT_TERMINAL_PROMPT=0; git ...`; bash/zsh: `GIT_TERMINAL_PROMPT=0 git ...`). Así, si faltan credenciales, el comando falla de inmediato en vez de esperar.
- **Solo el remoto `origin`**: `git fetch origin --prune`. No uses `git fetch --all` ni `git remote show origin`.
- **Sin editor**: nunca ejecutes un comando que abra un editor (por ejemplo `git commit` sin `-m`).
- **Si un comando no termina o pide datos por teclado**: no esperes ni respondas. Cancélalo, regístralo en el log como `ERROR` y detente (interactivo: explícale al usuario qué comando se colgó; delegado: `BLOQUEADO` con el comando exacto). No lo reintentes en bucle.

## Log de ejecución
Sirve para saber **qué estaba haciendo un agente y dónde se detuvo**. Ruta: `docs/ai/log.md` (un solo archivo por copia de trabajo, para todas las historias).

Lo escriben q-init, q-diagnose, q-impact y q-implement. agent-q no lo escribe (nunca edita): lo lee.

Formato: una línea por evento, **agregada al final** del archivo.
```
- <AAAA-MM-DD HH:MM> | <agente>[/<MODO>] | <ID-JIRA o -> | <EVENTO> | <paso o comando> | <resultado breve>
```
- `EVENTO`: `INICIO` (antes de hacer algo), `OK`, `ERROR`, `BLOQUEADO` o `DECISIÓN` (se devuelve una decisión pendiente).
- Ejemplo: `- 2026-01-15 10:32 | q-init/INSPECT | CTA-1234 | INICIO | git fetch origin --prune | -`

Reglas:
- Si el archivo no existe, créalo con el título `# Log de ejecución — Agente Q` y agrega tu línea.
- **Solo agregas líneas al final.** Nunca borres ni reescribas líneas anteriores.
- Escribe la línea `INICIO` **antes** de cada paso de tu procedimiento y **antes de cada comando de terminal** (con el comando exacto). Así, si te detienes, la última línea dice dónde. No hace falta una línea `OK` por cada comando: la siguiente línea `INICIO` indica que el anterior terminó.
- Al terminar (o al detenerte), escribe una línea de cierre con `OK`, `ERROR`, `BLOQUEADO` o `DECISIÓN` y el resultado en pocas palabras.
- Si un comando falla, escribe una línea `ERROR` con el mensaje resumido en una línea.
- Fecha y hora: úsalas solo si las conoces (por la terminal o el contexto). **No las inventes**: si no las conoces, escribe solo la fecha o `-`.
- Una línea por evento: no copies salidas completas de comandos, ni datos sensibles, secretos o el texto de la historia.
- El log **nunca se incluye en un commit** y sus cambios no cuentan como cambios del usuario.
- El log no debe frenar el trabajo: si no puedes escribirlo, continúa y dilo en tu respuesta final.

## Base de datos compartida
- Varios microservicios comparten la misma base de datos.
- El DDL y las migraciones viven en el **repositorio de esquemas**, no en el microservicio:
  - La ausencia de Flyway, Liquibase o scripts DDL en el microservicio **es esperada y no es un hallazgo**.
  - Ningún agente modifica el repositorio de esquemas. Los cambios de esquema se **proponen** en `docs/ai/<ID-JIRA>/schema-changes.sql`, con estrategia compatible hacia atrás (expand/contract), para que el equipo los lleve al repositorio de esquemas.
  - Una tabla puede ser usada por otros microservicios aunque no se vea en el código; considéralo al evaluar riesgos.
- **Repositorio de esquemas en el workspace (opcional)**: si el workspace incluye también el repositorio de esquemas (workspace multi-raíz), úsalo en modo lectura para validar tablas, columnas, tipos, índices y restricciones. Si no está, marca como **[Supuesto]** todo lo relacionado con la estructura real de la base.

## Datos sensibles
- Se consideran sensibles: documentos de identidad, números de cuenta y tarjeta, montos y saldos de clientes, datos de contacto, credenciales y tokens.
- No deben aparecer completos en logs, respuestas de error, cache sin protección, pruebas ni documentos generados. Usa datos ficticios en pruebas y ejemplos.
- Nunca escribas secretos, credenciales ni cadenas de conexión en código, configuración o documentos.

## Rutas de documentos (contrato entre agentes)

| Documento | Ruta | Lo produce | Lo consume |
|---|---|---|---|
| Historia | `docs/ai/<ID-JIRA>/story.md` | q-init | q-impact, q-implement |
| Diagnóstico | `docs/ai/diagnosis.md` | q-diagnose | q-impact |
| Análisis de impacto | `docs/ai/<ID-JIRA>/impact.md` | q-impact | q-implement |
| Plan de implementación | `docs/ai/<ID-JIRA>/plan.md` | q-implement | q-implement, agent-q |
| Cambios de esquema propuestos | `docs/ai/<ID-JIRA>/schema-changes.sql` | q-implement | Equipo (repo de esquemas) |
| Informe de implementación | `docs/ai/<ID-JIRA>/implementation.md` | q-implement | Equipo (pull request) |
| Log de ejecución (no se versiona) | `docs/ai/log.md` | q-init, q-diagnose, q-impact, q-implement | agent-q, usuario |

- Si el requerimiento no tiene ID de Jira, pídelo. Si el usuario no tiene uno, usa `SIN-ID-<nombre-corto>` y avísalo.

## Estados de los documentos (gates)
Cada documento lleva en su cabecera un campo `estado`:
- `Borrador`: generado por un agente, pendiente de revisión humana.
- `Aprobado`: la persona lo revisó y aprobó. Se registra quién aprobó y la fecha (`aprobado-por`, `fecha-aprobacion`).
- `Bloqueado`: el agente no pudo continuar por preguntas sin respuesta.

Reglas:
- Un agente **nunca** cambia un documento a `Aprobado` por iniciativa propia; solo cuando el usuario lo aprueba explícitamente (en el chat del agente, o en el de agent-q, que lo transmite citando sus palabras), y debe registrarlo.
- q-impact solo analiza una historia registrada en `story.md`.
- q-implement solo trabaja en la rama `feature/<ID-JIRA>`, solo crea el plan sobre un análisis de impacto `Aprobado`, y solo modifica código cuando `plan.md` está `Aprobado`.
- `story.md` no lleva estado de aprobación: es el registro literal de la historia que dio el usuario.
