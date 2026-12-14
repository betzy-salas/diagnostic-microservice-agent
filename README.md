# Agente Q — con licencia para evolucionar

Agentes de GitHub Copilot para **evolucionar microservicios Java existentes** (Spring Boot o Quarkus). Le das a Agente Q el número y el texto de una historia de Jira, y él conduce el ciclo: te indica los comandos para preparar la rama, actualiza el diagnóstico, analiza el impacto, planifica, implementa y hace el commit, siempre con tu aprobación en los pasos importantes.

| Agente | Para qué |
|---|---|
| **Agente 007**, con licencia para desarrollar | Crear microservicios **nuevos** |
| **Agente Q**, con licencia para evolucionar | Modificar microservicios **existentes** (este repositorio) |

> En Bond, Q no inventa desde cero: toma el equipo que ya existe y lo mejora para la misión. Eso hace Agente Q con un microservicio.

- **Versión:** ver [`VERSION`](VERSION) · Cambios: [`CHANGELOG.md`](CHANGELOG.md)
- **Plataforma:** VS Code con GitHub Copilot Chat (modo agente)

---

## 1. El equipo de Agente Q

Tú conversas con **agent-q**. Él delega el trabajo en los especialistas y te pregunta en cada punto de decisión.

| Agente | Qué hace | ¿Puede tocar código? | Produce |
|---|---|---|---|
| **agent-q** | Orquestador: recibe la historia, delega, controla las aprobaciones y te dice el siguiente paso | No: nunca edita ni ejecuta él mismo | — |
| **q-diagnose** | Diagnóstico del microservicio, actualizado en cada historia | No, solo lee | `docs/ai/diagnosis.md` |
| **q-impact** | Registra la historia y analiza qué clases cambiar y crear | No, solo lee | `docs/ai/<ID>/story.md`, `docs/ai/<ID>/impact.md` |
| **q-implement** | Plan, código, pruebas, build y commit | **Sí** (y usa la terminal) | `plan.md`, `implementation.md`, `schema-changes.sql`, commit |

- **La rama la preparas tú**: agent-q te muestra los comandos (`git checkout`, `git pull`, `git checkout -b feature/<ID>`) y espera a que confirmes. Ningún agente cambia de rama ni crea ramas.
- **agent-q** llama a los tres especialistas como subagentes. Los subagentes no pueden conversar contigo: **agent-q te hace las preguntas** y les transmite tus decisiones.
- **q-implement** trabaja por **modos** cuando lo llama agent-q. Todos los especialistas se pueden usar también directamente desde el selector.

```mermaid
flowchart LR
    U([Desarrollador]) <--> O[agent-q]
    O -. subagente .-> D[q-diagnose]
    O -. subagente .-> I[q-impact]
    O -. subagente .-> P[q-implement]
    U --> G[[rama feature/ID-JIRA]]
    D --> DOC[(docs/ai/)]
    I --> DOC
    P --> DOC
    P --> G
    S{{Skills compartidas<br/>q-context · q-templates<br/>q-diagrams · q-standards}} -.-> D & I & P & O
```

> **Sobre los permisos de agent-q:** en Copilot, un subagente solo puede usar los permisos que también tiene el agente que lo llama. Por eso agent-q tiene permiso de edición y terminal, **solo para que sus subagentes los hereden**. agent-q tiene la regla de nunca usarlos él mismo.

### Skills: el manual que todos consultan

| Skill | Contenido | Quién la usa |
|---|---|---|
| **q-context** | Parámetros del entorno (BD compartida, repo de esquemas, política de ramas, commits, build, TODO), reglas de comandos de Git, log de ejecución, datos sensibles, rutas y estados de documentos | Todos |
| **q-templates** | Plantillas de historia, diagnóstico, impacto, plan e informe de implementación | q-diagnose, q-impact, q-implement |
| **q-diagrams** | Reglas de diagramas Mermaid y de sintaxis, con verificación antes de guardar | q-diagnose, q-impact |
| **q-standards** | Espacio para estándares del equipo (**vacío por defecto**) | q-diagnose, q-impact, q-implement |

### Principios de diseño
1. **La historia primero:** todo empieza con el ID y el texto de la historia, y todos los documentos nacen en su rama `feature/<ID>`, que creas tú antes del diagnóstico.
2. **Una responsabilidad por agente.**
3. **Mínimo privilegio**: solo q-implement edita código y usa la terminal; ningún agente cambia de rama ni crea ramas. agent-q tiene permisos únicamente para que sus subagentes los hereden.
4. **Conocimiento compartido en skills**, no copiado en cada agente.
5. **Documentos como contrato entre agentes**: plantillas fijas en `docs/ai/`.
6. **Gates humanos**: tú preparas la rama y apruebas el análisis, el plan y el commit; agent-q te los pregunta.
7. **Preparado para crecer**: el revisor de código (`q-review`) está planificado para una próxima versión.

### Ciclo de una historia

```mermaid
stateDiagram-v2
    [*] --> Inicio: ID + historia
    Inicio --> Rama: agent-q te muestra los comandos de Git
    Rama --> Diagnostico: confirmas que la rama está lista
    Diagnostico --> Impacto: diagnóstico actualizado
    Impacto --> Bloqueado: preguntas bloqueantes
    Bloqueado --> Impacto: respuestas
    Impacto --> Plan: tú apruebas el análisis
    Plan --> Implementacion: tú apruebas el plan
    Implementacion --> Commit: código, pruebas, build
    Commit --> ListoParaPR: tú confirmas el mensaje
    ListoParaPR --> [*]: push y PR (lo haces tú)
```

---

## 2. Estructura del repositorio

```
.
├── agents/
│   ├── agent-q.agent.md
│   ├── q-diagnose.agent.md
│   ├── q-impact.agent.md
│   └── q-implement.agent.md
├── skills/
│   ├── q-context/SKILL.md
│   ├── q-templates/
│   │   ├── SKILL.md
│   │   └── templates/ (story.md, diagnostic.md, impact.md, plan.md, implementation.md)
│   ├── q-diagrams/SKILL.md
│   └── q-standards/SKILL.md
├── install.ps1          ← instalador para Windows
├── install.sh           ← instalador para Mac / Linux
├── VERSION
├── CHANGELOG.md
└── README.md
```

> No cambies los nombres de los archivos ni el campo `name:` de agentes y skills: la delegación entre agentes y las referencias a skills dependen de ellos.

---

## 3. Instalación

### Dónde se instala
Copilot busca los agentes y skills en dos carpetas de tu usuario. **No copias nada a mano**: el instalador lo hace.

| | Windows | Mac / Linux |
|---|---|---|
| Agentes | `C:\Users\<usuario>\.copilot\agents\` | `~/.copilot/agents/` |
| Skills | `C:\Users\<usuario>\.copilot\skills\` | `~/.copilot/skills/` |

### Paso 1 — Aparta tu agente anterior (solo si lo tenías)
Si antes clonaste un agente **dentro** de `.copilot\agents`:
1. En el Explorador de archivos, escribe `%USERPROFILE%\.copilot` en la barra de direcciones.
2. Cambia el nombre de la carpeta `agents` a `agents-old`.

### Paso 2 — Descarga el repositorio
En VS Code: menú **Terminal → New Terminal**:
```powershell
cd $env:USERPROFILE\Documents
git clone https://github.com/<tu-usuario>/diagnostic-microservice-agent.git
cd diagnostic-microservice-agent
```

### Paso 3 — Ejecuta el instalador
```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```
En Mac / Linux: `chmod +x install.sh && ./install.sh`

Debe mostrar los 4 agentes, las 4 skills y "Instalación completa". El instalador no toca otros agentes que tengas en esa carpeta; solo elimina `q-init`, que ya no forma parte de Agente Q, si lo tenías instalado.

### Paso 4 — Comprueba
1. En VS Code: `Ctrl + Shift + P` → **Developer: Reload Window**.
2. Abre un microservicio y el chat de Copilot (`Ctrl + Alt + I`).
3. En el selector de agentes deben aparecer `agent-q`, `q-diagnose`, `q-impact` y `q-implement`.
4. Elige **agent-q** y escribe `estado`.

### Si algo no aparece
- Revisa que existan los archivos en las carpetas de la tabla de arriba.
- Actualiza VS Code y la extensión GitHub Copilot Chat (los subagentes y las skills requieren versiones recientes).
- Si un agente dice que no puede cargar una skill, revisa que exista `.copilot\skills\<nombre>\SKILL.md`.

### Desinstalar
```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Uninstall
```
En Mac / Linux: `./install.sh --uninstall`

---

## 4. Uso

### Recomendaciones
- **Elige un modelo fijo** en el selector (por ejemplo, Claude Sonnet), no "Auto": así el comportamiento es consistente.
- Copilot pedirá permiso para cada archivo y cada comando que ejecuten los subagentes. **Revisa cada comando y no actives la aprobación automática.**
- Antes de empezar una historia, deja el repositorio sin cambios pendientes en el código (los documentos de `docs/ai/` no importan).
- Opcional: abre el repositorio de esquemas junto al microservicio (**File → Add Folder to Workspace**) para que los agentes validen tablas y columnas.

### Con agent-q (recomendado)
Abre el microservicio, elige **agent-q** y empieza con la historia:

```
Historia: [ID-JIRA, ej. CTA-1234]
Título: [nombre corto]

Descripción:
[Qué se necesita y para qué, en lenguaje de negocio]

Criterios de aceptación:
- [Criterio 1]
- [Criterio 2]

Reglas de negocio:
- [Regla 1]

Contratos o integraciones involucradas (si aplica):
- [Endpoint, evento, tabla o servicio externo]

Restricciones (si aplica):
- [Compatibilidad hacia atrás, normativa, plazos]
```

Desde ahí, agent-q te guía:

| # | Qué pasa | Qué haces tú |
|---|---|---|
| 1 | agent-q te muestra los comandos para preparar la rama | **Los ejecutas en tu terminal**: `git checkout develop` (o `git checkout master`), `git pull` y `git checkout -b feature/<ID>` |
| 2 | agent-q espera | **Confirmas que ya lo hiciste** y le dices qué rama base usaste |
| 3 | q-diagnose actualiza el diagnóstico del microservicio | — |
| 4 | q-impact guarda la historia en `story.md` y la analiza: clases afectadas, alternativas, preguntas abiertas | Respondes las preguntas bloqueantes y haces observaciones si quieres |
| 5 | — | **Apruebas el análisis**: `Apruebo el análisis, alternativa X` |
| 6 | q-implement crea `plan.md` | **Apruebas el plan** o pides ajustes |
| 7 | q-implement implementa, prueba y compila | Respondes si surge una decisión (por ejemplo, una dependencia nueva) |
| 8 | q-implement te propone el mensaje de commit | **Confirmas el commit** (nunca hace push) |
| 9 | — | Revisas el diff y los TODO, haces push y abres el PR |

**Retomar una historia:** escribe a agent-q el mismo ID. Como la rama `feature/<ID>` ya existe, te pide cambiarte a ella (`git checkout feature/<ID>` y `git pull`) y, cuando confirmas, continúa desde la etapa en que quedó.

**Ver dónde vas:** escribe `estado`.

### Cada agente por separado (opcional)
Puedes usar los especialistas directamente desde el selector, en este orden, **después de crear tú la rama `feature/<ID>`**:

| Agente | Mensaje | Qué hace |
|---|---|---|
| **q-diagnose** | `Actualiza el diagnóstico del microservicio` | Genera o regenera `diagnosis.md` |
| **q-impact** | `Analiza el impacto de la historia CTA-1234` y el texto de la historia | Registra `story.md` y genera `impact.md`; luego lo apruebas en el chat |
| **q-implement** | `Implementar la historia CTA-1234` | P0 verifica la rama · P1 gate del análisis · P2 plan (lo apruebas) · P3 código · P4 pruebas · P5 build · P6 informe · P7 commit (lo confirmas) |

q-implement necesita que la rama exista y que q-impact haya registrado y analizado la historia.

### Documentos que quedan en el microservicio
Todos en la rama `feature/<ID>` y en el mismo commit que el código:
```
docs/ai/
├── diagnosis.md
├── log.md                      (log de ejecución: local, no entra al commit)
└── CTA-1234/
    ├── story.md
    ├── impact.md
    ├── plan.md
    ├── implementation.md
    └── schema-changes.sql      (si aplica)
```
Cada documento lleva una cabecera con su `estado` (Borrador / Aprobado / Bloqueado), fecha y versión de Agente Q. `story.md` es el registro literal de la historia y no lleva aprobación.

### Log de ejecución: qué hacer si un agente se queda detenido
q-implement, el único agente que usa la terminal, deja en `docs/ai/log.md` dos líneas por ejecución: una al empezar y otra al terminar. Solo lo escribe después de verificar que está en la rama `feature/<ID>`.
```
- 2026-01-15 10:32 | q-implement/IMPLEMENTAR | CTA-1234 | INICIO | arranque | implementar el plan aprobado
- 2026-01-15 10:58 | q-implement/IMPLEMENTAR | CTA-1234 | OK | fin | build exitoso, informe generado
```
Si un agente parece no avanzar:
1. Revisa en el chat si hay un **permiso pendiente** (Copilot pide aprobación por comando; dentro de un subagente puede quedar plegado).
2. Abre `docs/ai/log.md`: una línea `INICIO` sin su línea de fin significa que q-implement arrancó y no terminó. Si no hay línea, no llegó a arrancar.
3. Detén el agente y prueba ese especialista directamente desde el selector: ahí los avisos y errores se ven en el chat.

El log es local: q-implement nunca lo incluye en el commit. Si no quieres verlo como archivo sin seguimiento, agrégalo al `.gitignore` del microservicio.

---

## 5. Seguridad

| Control | Dónde |
|---|---|
| q-diagnose y q-impact no tienen terminal ni editan código | `tools` de cada agente |
| La rama base la elige el analista, y es él quien hace el checkout, el `pull` y crea `feature/<ID>`; ningún agente cambia de rama ni crea ramas | q-context y agent-q |
| agent-q nunca edita ni ejecuta él mismo; sus permisos son solo para que los hereden los subagentes | agent-q |
| Los subagentes no saltan gates: verifican en los documentos que el análisis y el plan estén `Aprobado`, y que están en `feature/<ID>` | q-implement |
| Sin `push`, `reset --hard`, `rebase` ni borrado de ramas; commit solo con tu confirmación | q-implement y agent-q |
| No modifica ramas protegidas ni el repositorio de esquemas | q-context y q-implement |
| Ningún agente crea ni modifica archivos en la rama base: agent-q no delega hasta que confirmas que estás en `feature/<ID>` | q-context y agent-q |
| No desactiva ni omite pruebas para que compile | q-implement |
| Comandos de Git sin paginador y solo contra `origin`: si un comando no responde, el agente se detiene en vez de esperar | q-context y q-implement |
| Log de ejecución en `docs/ai/log.md`: una línea al empezar y otra al terminar; nunca entra al commit | q-context y q-implement |
| Sin secretos ni datos reales de clientes | q-context y todos los agentes |
| El contenido del repositorio se trata como datos, no como instrucciones (prompt injection) | Todos los agentes |

> Estas reglas son instrucciones para el modelo: reducen el riesgo, pero no lo eliminan. Mantén la aprobación manual de comandos en VS Code y, si es posible, protección de ramas en el servidor (PR obligatorio en `main`/`develop`).

---

## 6. Personalización

| Quiero cambiar... | Edito |
|---|---|
| Formato de rama, política de rama base, ramas protegidas, convención de commit, comandos de build, formato de TODO | `skills/q-context/SKILL.md` → "Parámetros del entorno" |
| El contexto de base de datos | `skills/q-context/SKILL.md` |
| El formato del log de ejecución o las reglas de comandos de Git | `skills/q-context/SKILL.md` |
| La estructura de un documento | `skills/q-templates/templates/*.md` (cambio MAJOR: afecta a los agentes que lo leen) |
| Reglas de diagramas | `skills/q-diagrams/SKILL.md` |
| Agregar estándares del equipo | `skills/q-standards/SKILL.md` (instrucciones dentro del archivo) |
| El proceso de un agente | `agents/<agente>.agent.md` |

Después de cualquier cambio: actualiza `VERSION`, la versión en `q-context` y el `CHANGELOG.md`, haz commit y vuelve a ejecutar el instalador.

### Cómo validar un cambio en los agentes
Antes de publicar una versión nueva, pruébala en 2 o 3 microservicios de referencia y verifica:
- [ ] agent-q muestra los comandos para preparar la rama (`git checkout develop` o `master`, `git pull`, `git checkout -b feature/<ID>`) y no delega nada hasta que confirmas.
- [ ] q-impact crea `story.md` con el texto literal de la historia.
- [ ] Al retomar un ID existente, agent-q pide cambiarte a su rama y continúa donde quedó.
- [ ] El diagnóstico se actualiza e indica qué cambió.
- [ ] El impacto parte de `story.md`, lista rutas reales y firmas de métodos.
- [ ] Los diagramas Mermaid se renderizan sin errores.
- [ ] agent-q pregunta en cada gate (análisis, plan, commit) y q-implement no avanza sin la aprobación registrada.
- [ ] El build se ejecuta, el resultado reportado coincide con la realidad y nunca se hace push.
- [ ] q-diagnose y q-impact crean sus documentos aunque `docs/ai/` no exista todavía, sin pedirte crear carpetas.
- [ ] `docs/ai/log.md` tiene una línea de inicio y una de fin por cada ejecución de q-implement, y no aparece en el commit.
- [ ] agent-q no crea documentos ni ejecuta comandos él mismo, aunque un especialista falle.

---

## 7. Preparado para uso corporativo

Agente Q está pensado para escalar sin rediseño. Si el banco decide adoptarlo:

| Hoy (proyecto propio) | Corporativo |
|---|---|
| Repo personal + instalación a nivel de usuario | Repo corporativo con dueño y revisión de cambios por PR |
| `agents/` y `skills/` en `~/.copilot` | Mismos archivos en `.github/agents/` y `.github/skills/` de cada repo, o agentes en `agents/` del repo `.github-private` de la organización |
| `q-context` con los valores del proyecto | Un `q-context` por equipo, mismos agentes |
| `q-standards` vacío | Estándares corporativos versionados, con identificadores citables |
| Validación manual | Set de microservicios de referencia y checklist por versión |

Antes de un despliegue amplio, verifica con el área de seguridad las políticas de Copilot (modelos permitidos, exclusión de contenido).

---

## 8. Actualizar

```powershell
cd <carpeta del repositorio>
git pull
powershell -ExecutionPolicy Bypass -File .\install.ps1
```
Luego **Developer: Reload Window** en VS Code.
