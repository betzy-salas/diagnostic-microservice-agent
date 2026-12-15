# Changelog

Todos los cambios relevantes de Agente Q se registran en este archivo.

Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y versionado semántico:
- **MAJOR**: cambios que rompen el contrato entre agentes (rutas o estructura de documentos, nombres de agentes).
- **MINOR**: nuevas capacidades compatibles (nuevas verificaciones, nuevos agentes o skills).
- **PATCH**: ajustes de redacción o correcciones que no cambian el comportamiento esperado.

Cuando cambies la versión, actualízala también en `VERSION` y en `skills/q-context/SKILL.md`.

## [Planificado]
- `q-review`: revisión de código independiente con veredicto, trazabilidad contra el análisis de impacto y modo de corrección de observaciones en `q-implement`.

## [1.0.0] - 2026-12-08
Primera versión de **Agente Q, con licencia para evolucionar**: agentes de GitHub Copilot para evolucionar microservicios Java existentes (Spring Boot o Quarkus). Complementa a Agente 007, que crea microservicios nuevos.

### Agentes
- `agent-q`: orquestador. Cada conversación empieza con el ID y el texto de una historia; le muestra al analista los comandos de Git para preparar la rama `feature/<ID-JIRA>` y espera su confirmación, delega todo el trabajo técnico en los especialistas como subagentes, controla los gates de aprobación (análisis, plan y commit), retoma historias en curso y ofrece el comando `estado`. Tiene permisos de edición y terminal solo para que sus subagentes los hereden; nunca los usa él mismo.
- `q-diagnose`: diagnóstico técnico y funcional del microservicio (solo lectura), actualizado en cada historia, con inventario de datos, hallazgos y diagramas de componentes, clases y secuencia.
- `q-impact`: registro de la historia en `story.md` y análisis de impacto, a nivel de clase y método (solo lectura), con alternativas, riesgos, plan de pruebas y diagrama de clases del cambio.
- `q-implement`: plan aprobable (`plan.md`), implementación en la rama `feature/<ID-JIRA>`, pruebas, compilación, TODO de lo no resuelto y commit con confirmación; nunca hace push. Funciona de forma interactiva o delegado por `agent-q` mediante modos (`PLAN`, `APROBAR-PLAN`, `IMPLEMENTAR`, `COMMIT`).

### Skills compartidas
- `q-context`: parámetros del entorno (base de datos compartida, repositorio de esquemas, ramas, commits, build, TODO), reglas de comandos de Git, log de ejecución, datos sensibles, rutas y estados de documentos.
- `q-templates`: plantillas de historia, diagnóstico, impacto, plan e informe de implementación.
- `q-diagrams`: reglas para diagramas Mermaid, reglas de sintaxis y verificación antes de guardar.
- `q-standards`: espacio para estándares del equipo (vacío por defecto).

### Funcionamiento
- Documentos con nombres en inglés en `docs/ai/` del microservicio (`diagnosis.md`) y por historia en `docs/ai/<ID-JIRA>/` (`story.md`, `impact.md`, `plan.md`, `implementation.md`, `schema-changes.sql`), todos en la rama `feature/<ID-JIRA>`. Se escriben directamente en su ruta; las carpetas que faltan se crean automáticamente.
- Cada documento se crea copiando su plantilla y, antes de guardarlo, se verifica contra ella (títulos, orden y columnas).
- Los agentes leen las skills desde la carpeta de usuario de Copilot (`~/.copilot/skills/`) si Copilot no se las entrega automáticamente.
- Estados de documento (`Borrador`, `Aprobado`, `Bloqueado`): `q-implement` solo crea el plan sobre un análisis aprobado y solo modifica código con el plan aprobado.
- Flujo de Git: la rama de trabajo la crea el analista al inicio de la historia, con los comandos que le muestra `agent-q` (`git checkout develop` o `master`, `git pull`, `git checkout -b feature/<ID-JIRA>`); ningún agente cambia de rama ni crea ramas.
- Log de ejecución en `docs/ai/log.md`: cada especialista deja una línea al empezar y otra al terminar, para saber si arrancó y si terminó. Es local: nunca se incluye en un commit, y nunca se escribe fuera de la rama `feature/<ID-JIRA>` (la rama base queda intacta).
- Comandos de Git sin paginador y solo contra el remoto `origin`: si un comando no responde, el agente se detiene y lo reporta en vez de quedarse esperando.
- Protección contra prompt injection: el contenido del repositorio se trata como datos, no como instrucciones.
- Instaladores `install.ps1` (Windows) e `install.sh` (Mac / Linux).
