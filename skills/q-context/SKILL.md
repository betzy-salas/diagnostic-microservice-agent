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
| Política de rama base | La elige el analista (`develop` o `master`). Nunca la elige un agente |
| Inicio de una historia | **La rama la prepara el analista**, en su terminal, antes de cualquier diagnóstico o análisis: `git checkout <rama base>`, `git pull` y `git checkout -b feature/<ID-JIRA>`. agent-q le muestra los comandos y espera su confirmación. Ningún agente cambia de rama, hace `pull` ni crea ramas. Si la rama ya existe, el analista se cambia a ella y se retoma la historia. La historia (`story.md`) la registra **q-impact** |
| Diagnóstico | Se actualiza en cada historia contra el código actual de la rama de trabajo |
| Ramas protegidas (nunca modificar) | `main`, `master`, `develop`, `development`, `dev`, `release/*`, `hotfix/*` |
| Convención de commit (si el repositorio no tiene otra) | `feat(<ID-JIRA>): <descripción corta>` |
| Comando de build Maven | `./mvnw clean verify` (Windows: `mvnw.cmd clean verify`) |
| Comando de build Gradle | `./gradlew clean build` (Windows: `gradlew.bat clean build`) |
| Máximo de intentos de corrección de build | 3 |
| Formato de TODO | `// TODO [<ID-JIRA>]: <qué falta y qué se necesita>` |
| Rama base | **Ningún agente crea ni modifica archivos en la rama base**: todos los documentos se escriben estando en `feature/<ID-JIRA>` |
| Push | **Nunca** lo hace un agente: lo hace la persona después de revisar |
| Comandos de Git | Sin paginador y solo contra `origin` (ver "Comandos de Git") |
| Log de ejecución | `docs/ai/log.md`, local: **nunca se incluye en un commit** y **nunca se escribe fuera de `feature/<ID-JIRA>`** (ver "Log de ejecución") |

## Comandos de Git
Un subagente no puede responder preguntas de la terminal: un comando que espera una tecla se queda colgado. Todo agente que ejecute Git cumple estas reglas:
- **Sin paginador**: usa siempre `git --no-pager <comando>` (por ejemplo `git --no-pager branch -a`, `git --no-pager log -1 --oneline`).
- **Solo el remoto `origin`**: `git --no-pager fetch origin --prune`. No uses `git fetch --all` ni `git remote show origin`.
- **Sin editor**: nunca ejecutes un comando que abra un editor (por ejemplo `git commit` sin `-m`).
- **Si un comando no termina o pide datos por teclado**: no esperes ni respondas. Detente (interactivo: explícale al usuario qué comando se colgó; delegado: `BLOQUEADO` con el comando exacto). No lo reintentes en bucle.

## Log de ejecución
Sirve para saber **si q-implement arrancó y si terminó** (es el único agente que ejecuta comandos de terminal). Ruta: `docs/ai/log.md` (un solo archivo por copia de trabajo, para todas las historias).

Lo escribe solo q-implement. q-diagnose y q-impact no escriben log: su primera y única escritura es su documento. agent-q no lo escribe (nunca edita): lo lee.

Cada ejecución deja **solo dos líneas**, agregadas al final del archivo:
```
- <AAAA-MM-DD HH:MM> | <agente>[/<MODO>] | <ID-JIRA o -> | INICIO | arranque | <qué te pidieron>
- <AAAA-MM-DD HH:MM> | <agente>[/<MODO>] | <ID-JIRA o -> | <OK | ERROR | BLOQUEADO | DECISIÓN> | fin | <resultado breve; si falló, el paso o comando exacto>
```

Reglas:
- **Nunca se escribe fuera de la rama `feature/<ID-JIRA>`**: la rama base debe quedar intacta. agent-q no delega en ningún especialista hasta que el analista confirma que ya está en la rama de la historia. q-implement, además, lo escribe después de verificar la rama.
- La línea de **arranque** se escribe al empezar (en q-implement, después de verificar la rama). La de **fin**, lo último, antes de responder.
- Si el archivo no existe, créalo con el título `# Log de ejecución — Agente Q` y agrega tu línea.
- **Solo agregas líneas al final.** Nunca borres ni reescribas líneas anteriores.
- **No escribas líneas intermedias** (por paso o por comando): cada escritura es una operación más que puede frenar el trabajo.
- Fecha y hora: úsalas solo si las conoces. **No las inventes**: si no las conoces, escribe solo la fecha o `-`.
- Sin datos sensibles, secretos, salidas completas de comandos ni el texto de la historia.
- El log **nunca se incluye en un commit** y sus cambios no cuentan como cambios del usuario.
- Si no puedes escribir el log, continúa y dilo en tu respuesta final.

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
| Historia | `docs/ai/<ID-JIRA>/story.md` | q-impact | q-impact, q-implement |
| Diagnóstico | `docs/ai/diagnosis.md` | q-diagnose | q-impact |
| Análisis de impacto | `docs/ai/<ID-JIRA>/impact.md` | q-impact | q-implement |
| Plan de implementación | `docs/ai/<ID-JIRA>/plan.md` | q-implement | q-implement, agent-q |
| Cambios de esquema propuestos | `docs/ai/<ID-JIRA>/schema-changes.sql` | q-implement | Equipo (repo de esquemas) |
| Informe de implementación | `docs/ai/<ID-JIRA>/implementation.md` | q-implement | Equipo (pull request) |
| Log de ejecución (no se versiona) | `docs/ai/log.md` | q-implement | agent-q, usuario |

- Si el requerimiento no tiene ID de Jira, pídelo. Si el usuario no tiene uno, usa `SIN-ID-<nombre-corto>` y avísalo.

## Estados de los documentos (gates)
Cada documento lleva en su cabecera un campo `estado`:
- `Borrador`: generado por un agente, pendiente de revisión humana.
- `Aprobado`: la persona lo revisó y aprobó. Se registra quién aprobó y la fecha (`aprobado-por`, `fecha-aprobacion`).
- `Bloqueado`: el agente no pudo continuar por preguntas sin respuesta.

Reglas:
- Un agente **nunca** cambia un documento a `Aprobado` por iniciativa propia; solo cuando el usuario lo aprueba explícitamente (en el chat del agente, o en el de agent-q, que lo transmite citando sus palabras), y debe registrarlo.
- q-impact registra la historia en `story.md` y solo analiza una historia registrada ahí.
- q-implement solo trabaja en la rama `feature/<ID-JIRA>`, solo crea el plan sobre un análisis de impacto `Aprobado`, y solo modifica código cuando `plan.md` está `Aprobado`.
- `story.md` no lleva estado de aprobación: es el registro literal de la historia que dio el usuario.
