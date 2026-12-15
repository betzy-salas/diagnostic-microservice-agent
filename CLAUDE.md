# Agente Q — contexto del proyecto

Este repositorio contiene **Agente Q, con licencia para evolucionar**: un kit de agentes personalizados de **GitHub Copilot** (VS Code) para evolucionar microservicios Java **existentes** (Spring Boot o Quarkus). Complementa a Agente 007, que crea microservicios nuevos.

Aquí no hay código Java: el "código" son archivos Markdown con instrucciones para los agentes. Tu trabajo en este repo es mantener y mejorar esos archivos.

## Estructura

El kit vive en la raíz del repositorio:

```
.
├── agents/            agent-q, q-diagnose, q-impact, q-implement (*.agent.md)
├── skills/
│   ├── q-context/     parámetros del entorno, rutas y estados de documentos
│   ├── q-templates/   plantillas en templates/ (story, diagnostic, impact, plan, implementation)
│   ├── q-diagrams/    reglas y sintaxis Mermaid
│   └── q-standards/   estándares del equipo (vacío por defecto)
├── install.ps1 / install.sh   copian agents/ y skills/ a ~/.copilot/
├── VERSION, CHANGELOG.md, README.md
```

Copilot **no** lee los agentes desde este repo: los lee desde `~/.copilot/agents` y `~/.copilot/skills`. Después de cualquier cambio hay que ejecutar el instalador y recargar VS Code.

## Cómo funciona el kit

Flujo "la historia primero". El usuario le da a `agent-q` el ID de Jira y el texto de la historia:

1. **El analista prepara la rama a mano.** `agent-q` le muestra los comandos (`git checkout develop` o `git checkout master`, `git pull`, `git checkout -b feature/<ID-JIRA>`) y no delega nada hasta que confirma. En una retoma: `git checkout feature/<ID-JIRA>` y `git pull`.
2. `q-diagnose`: actualiza `docs/ai/diagnosis.md` en cada historia. Solo lectura.
3. `q-impact`: registra `docs/ai/<ID-JIRA>/story.md` con el texto literal y genera `docs/ai/<ID-JIRA>/impact.md`. No toca código. Gate: el usuario aprueba.
4. `q-implement` (modos `PLAN`, `APROBAR-PLAN`, `IMPLEMENTAR`, `COMMIT`): `plan.md` (gate), código, pruebas, build, `implementation.md`, `schema-changes.sql` y commit (gate). Nunca push.

`agent-q` es el orquestador: conversa con el usuario, delega todo en subagentes y controla los gates. Los subagentes no pueden conversar con el usuario; devuelven `RESULTADO: OK | REQUIERE DECISIÓN | BLOQUEADO`.

## Decisiones de diseño (no cambiar sin consultar)

- Una responsabilidad por agente; mínimo privilegio.
- El conocimiento compartido va en las skills, no copiado en cada agente.
- Las plantillas son el contrato entre agentes: cada documento se crea **copiando la plantilla** y se verifica contra ella antes de guardar.
- Nombres de agentes, skills, plantillas y artefactos en **inglés**; el contenido de instrucciones y documentos en **español**.
- **La rama la prepara el analista, no un agente.** Ningún agente cambia de rama, hace `pull` ni crea ramas: `agent-q` muestra los comandos y espera la confirmación. Push solo lo hace la persona.
- **Ningún agente crea ni modifica archivos en la rama base.** `agent-q` no delega hasta que el analista confirma que está en `feature/<ID-JIRA>`, y `q-implement` lo verifica en P0. `q-diagnose` y `q-impact` no tienen terminal: dependen de esa confirmación.
- **`agent-q` solo orquesta.** No ejecuta comandos ni crea documentos de los especialistas, aunque uno falle. El flujo tampoco debe obligar al usuario a elegir otro agente a mano.
- Contexto del entorno: base de datos compartida, esquemas en otro repositorio (la falta de migraciones no es un hallazgo; los cambios de BD solo se proponen).
- Log de ejecución en `docs/ai/log.md` (formato en `q-context`): solo lo escribe `q-implement` (dos líneas por ejecución: arranque y fin); es local y nunca entra a un commit. **`q-diagnose` y `q-impact` no escriben log**: no tienen terminal y su primera escritura debe ser su documento, creado con la herramienta de creación de archivos (que crea las carpetas). Agregar una línea a un archivo que no existe no crea la carpeta y los deja bloqueados. `agent-q` solo lo lee. No usar un log por paso o por comando: cada escritura es una operación más que puede frenar al agente.
- Los comandos de Git usan `--no-pager` y solo el remoto `origin` (reglas en `q-context`).
- La versión es **1.0.0** y el CHANGELOG describe una sola primera versión, hasta que la dueña decida publicar otra.

## Hechos del entorno real (VS Code del banco)

Verificados por la dueña:
- Usa el motor nuevo de Copilot: **los `handoffs` (botones entre agentes) no aparecen**. No usarlos.
- Un subagente solo puede usar las herramientas que también tiene quien lo invoca. Por eso `agent-q` declara `edit` y `execute`, con la regla de no usarlos él mismo.
- Los agentes no encuentran las skills solos: cada agente indica que están en `~/.copilot/skills/` y las lee desde ahí, también fuera del workspace.
- La herramienta de escritura crea las carpetas que faltan: los agentes escriben directo en la ruta final.
- Los modelos tienden a escribir documentos "de memoria" y a romper la sintaxis Mermaid; por eso existen las reglas de copiar la plantilla y de verificar los diagramas.
- Aunque tenga la regla de no hacerlo, `agent-q` puede intentar hacer el trabajo de un especialista cuando una delegación falla. Por eso la regla está reforzada en `agent-q`.
- En VS Code **1.147.0**, un comando de terminal lanzado por un agente usado directamente pide permiso y funciona; lanzado por un subagente delegado puede quedar colgado sin mostrar el aviso de permiso.

Sin confirmar:
- Con `tools: ['read', 'search', 'edit']`, `q-diagnose` no pudo crear archivos ni carpetas, ni delegado ni usado directamente (reportado por la dueña el 2026-12-14). En Copilot CLI crear un archivo es una herramienta distinta (`create`) de editarlo (`edit`); por eso los agentes declaran también `create` y `write`. Los nombres que el motor no reconoce se ignoran. **Sin probar** si eso lo resuelve.
- La causa probable de ese cuelgue son errores abiertos de VS Code (microsoft/vscode #350268, #350158, #351285). No se arregla con instrucciones.
- `q-implement` es el único especialista con terminal: delegado por `agent-q` podría colgarse por esa causa. `q-diagnose` y `q-impact` no usan terminal.

## Reglas para trabajar en este repo

- No puedes ejecutar Copilot desde aquí: distingue siempre lo **verificado** de lo **supuesto**, y no afirmes que algo funciona en VS Code sin que la dueña lo haya probado.
- No corrijas en caliente: agrupa los cambios y valida que ninguno contradiga a otro.
- Si cambias un nombre (agente, skill, plantilla, artefacto, modo), actualiza **todas** las referencias: agentes, skills, README y CHANGELOG.
- No cambies `VERSION` ni la estructura del CHANGELOG salvo que te lo pidan.
- Antes de dar un cambio por terminado, verifica:
  - el frontmatter YAML de agentes, skills y plantillas es válido y `name` coincide con el archivo o carpeta;
  - todo agente, skill, plantilla y modo mencionado existe;
  - no aparecen `handoffs`, `docs/ia` o `docs\ia`, `git fetch --all`, `git remote show` (salvo como prohibición) ni nombres en español de artefactos;
  - los bloques Mermaid del README se renderizan;
  - el instalador copia 4 agentes y 4 skills.
- Commits en español, formato `tipo: descripción`. No hagas push sin que te lo pidan.

## Pendientes

1. Probar el flujo completo en VS Code: `agent-q` muestra los comandos y espera la confirmación; `q-diagnose` y `q-impact` delegados (`q-impact` crea `story.md`); y si `q-implement` delegado ejecuta sus comandos de terminal sin colgarse.
2. Aligerar las plantillas de diagnóstico, impacto y plan: el equipo las encuentra densas. Esperar a que el equipo diga qué secciones usa.
3. Script de pruebas estáticas del kit (las verificaciones de arriba), para correr en cada commit.
4. Evals de comportamiento con un microservicio y historias de referencia, si se puede ejecutar Copilot desde la línea de comandos.
5. `q-review`: revisor de código independiente (planificado).
