# Agente Q — contexto del proyecto

Este repositorio contiene **Agente Q, con licencia para evolucionar**: un kit de agentes personalizados de **GitHub Copilot** (VS Code) para evolucionar microservicios Java **existentes** (Spring Boot o Quarkus). Complementa a Agente 007, que crea microservicios nuevos.

Aquí no hay código Java: el "código" son archivos Markdown con instrucciones para los agentes. Tu trabajo en este repo es mantener y mejorar esos archivos.

## Estructura

El kit vive en la raíz del repositorio (ya no existe la carpeta `copilot-agents/`):

```
.
├── agents/            agent-q, q-init, q-diagnose, q-impact, q-implement (*.agent.md)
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

1. `q-init` (modos `INSPECT`, `PREPARE`, `RESUME`): revisa el repo, actualiza la rama base que **elige siempre el usuario**, crea o retoma `feature/<ID-JIRA>` y registra `docs/ai/<ID-JIRA>/story.md`. No toca código.
2. `q-diagnose`: actualiza `docs/ai/diagnosis.md` en cada historia. Solo lectura.
3. `q-impact`: genera `docs/ai/<ID-JIRA>/impact.md` a partir de `story.md`. Solo lectura. Gate: el usuario aprueba.
4. `q-implement` (modos `PLAN`, `APROBAR-PLAN`, `IMPLEMENTAR`, `COMMIT`): `plan.md` (gate), código, pruebas, build, `implementation.md`, `schema-changes.sql` y commit (gate). Nunca push.

`agent-q` es el orquestador: conversa con el usuario, delega todo en subagentes y controla los gates. Los subagentes no pueden conversar con el usuario; devuelven `RESULTADO: OK | REQUIERE DECISIÓN | BLOQUEADO`.

## Decisiones de diseño (no cambiar sin consultar)

- Una responsabilidad por agente; mínimo privilegio.
- El conocimiento compartido va en las skills, no copiado en cada agente.
- Las plantillas son el contrato entre agentes: cada documento se crea **copiando la plantilla** y se verifica contra ella antes de guardar.
- Nombres de agentes, skills, plantillas y artefactos en **inglés**; el contenido de instrucciones y documentos en **español**.
- La rama base siempre se pregunta (se sugiere `develop`). Push solo lo hace la persona.
- Contexto del entorno: base de datos compartida, esquemas en otro repositorio (la falta de migraciones no es un hallazgo; los cambios de BD solo se proponen).
- Log de ejecución en `docs/ai/log.md` (formato en `q-context`): lo escriben los cuatro especialistas, una línea antes de cada paso y comando; es local y nunca entra a un commit. `agent-q` solo lo lee.
- Los comandos de Git son siempre no interactivos (reglas en `q-context`): un subagente no puede responder a la terminal.
- La versión se mantiene en **1.0.0** y el CHANGELOG describe una sola primera versión, hasta que la dueña decida publicar otra.

## Hechos verificados en el entorno real (VS Code del banco)

- Usa el motor nuevo de Copilot: **los `handoffs` (botones entre agentes) no aparecen**. No usarlos.
- Un subagente solo puede usar las herramientas que también tiene quien lo invoca. Por eso `agent-q` declara `edit` y `execute`, con la regla de no usarlos él mismo.
- Los agentes no encuentran las skills solos: cada agente indica que están en `~/.copilot/skills/` y las lee desde ahí.
- La herramienta de escritura crea las carpetas que faltan: los agentes escriben directo en la ruta final.
- Los modelos tienden a escribir documentos "de memoria" y a romper la sintaxis Mermaid; por eso existen las reglas de copiar la plantilla y de verificar los diagramas.
- **Observado el 2026-12-10:** `q-init` invocado por `agent-q` se quedó 15 minutos sin hacer nada visible. Causa no confirmada (hipótesis: un comando de Git esperando credenciales o un paginador, o un permiso de comando pendiente). A raíz de eso se agregaron el log de ejecución y las reglas de Git no interactivo, **aún sin probar en VS Code**.

## Reglas para trabajar en este repo

- No puedes ejecutar Copilot desde aquí: distingue siempre lo **verificado** de lo **supuesto**, y no afirmes que algo funciona en VS Code sin que la dueña lo haya probado.
- No corrijas en caliente: agrupa los cambios y valida que ninguno contradiga a otro (una corrección apresurada ya rompió algo antes).
- Si cambias un nombre (agente, skill, plantilla, artefacto, modo), actualiza **todas** las referencias: agentes, skills, README y CHANGELOG.
- No cambies `VERSION` ni la estructura del CHANGELOG salvo que te lo pidan.
- Antes de dar un cambio por terminado, verifica:
  - el frontmatter YAML de agentes, skills y plantillas es válido y `name` coincide con el archivo o carpeta;
  - todo agente, skill y plantilla mencionado existe;
  - no quedan restos de diseños anteriores (`handoffs`, modo `RAMA`, `docs/ia` o `docs\ia`, `git fetch --all`, `git remote show`, nombres en español de artefactos);
  - los bloques Mermaid del README se renderizan;
  - el instalador copia 5 agentes y 4 skills.
- Commits en español, formato `tipo: descripción`. No hagas push sin que te lo pidan.

## Pendientes

1. Probar en VS Code el flujo nuevo con `q-init` y registrar observaciones: confirmar con `docs/ai/log.md` dónde se detenía, y si `credential.interactive=never` y `GIT_TERMINAL_PROMPT=0` evitan que se cuelgue.
2. Aligerar las plantillas de diagnóstico, impacto y plan: el equipo las encuentra densas. Esperar a que el equipo diga qué secciones usa.
3. Script de pruebas estáticas del kit (las verificaciones de arriba), para correr en cada commit.
4. Evals de comportamiento con un microservicio y historias de referencia, si se puede ejecutar Copilot desde la línea de comandos.
5. `q-review`: revisor de código independiente (planificado).
