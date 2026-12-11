# Agente Q — con licencia para evolucionar

Agentes de GitHub Copilot para **evolucionar microservicios Java existentes** (Spring Boot o Quarkus). Le das a Agente Q el número y el texto de una historia de Jira, y él conduce todo el ciclo: prepara la rama, actualiza el diagnóstico, analiza el impacto, planifica, implementa y hace el commit, siempre con tu aprobación en los pasos importantes.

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
| **q-init** | Prepara el espacio de trabajo: rama base (la eliges tú), `feature/<ID>` y registro de la historia | No: solo Git y `docs/ai/<ID>/` | Rama `feature/<ID>`, `story.md` |
| **q-diagnose** | Diagnóstico del microservicio, actualizado en cada historia | No, solo lee | `docs/ai/diagnosis.md` |
| **q-impact** | Qué clases cambiar y crear, a partir de `story.md` | No, solo lee | `docs/ai/<ID>/impact.md` |
| **q-implement** | Plan, código, pruebas, build y commit | **Sí** (y usa la terminal) | `plan.md`, `implementation.md`, `schema-changes.sql`, commit |

- **agent-q** llama a los cuatro especialistas como subagentes. Los subagentes no pueden conversar contigo: **agent-q te hace las preguntas** y les transmite tus decisiones.
- **q-init** y **q-implement** trabajan por **modos** cuando los llama agent-q. Todos los especialistas se pueden usar también directamente desde el selector.

```mermaid
flowchart LR
    U([Desarrollador]) <--> O[agent-q]
    O -. subagente .-> N[q-init]
    O -. subagente .-> D[q-diagnose]
    O -. subagente .-> I[q-impact]
    O -. subagente .-> P[q-implement]
    N --> G[[rama feature/ID-JIRA]]
    N --> DOC[(docs/ai/)]
    D --> DOC
    I --> DOC
    P --> DOC
    P --> G
    S{{Skills compartidas<br/>q-context · q-templates<br/>q-diagrams · q-standards}} -.-> N & D & I & P & O
```

> **Sobre los permisos de agent-q:** en Copilot, un subagente solo puede usar los permisos que también tiene el agente que lo llama. Por eso agent-q tiene permiso de edición y terminal, **solo para que sus subagentes los hereden**. agent-q tiene la regla de nunca usarlos él mismo.

### Skills: el manual que todos consultan

| Skill | Contenido | Quién la usa |
|---|---|---|
| **q-context** | Parámetros del entorno (BD compartida, repo de esquemas, política de ramas, commits, build, TODO), reglas de comandos de Git, log de ejecución, datos sensibles, rutas y estados de documentos | Todos |
| **q-templates** | Plantillas de historia, diagnóstico, impacto, plan e informe de implementación | q-init, q-diagnose, q-impact, q-implement |
| **q-diagrams** | Reglas de diagramas Mermaid y de sintaxis, con verificación antes de guardar | q-diagnose, q-impact |
| **q-standards** | Espacio para estándares del equipo (**vacío por defecto**) | q-diagnose, q-impact, q-implement |

### Principios de diseño
1. **La historia primero:** todo empieza con el ID y el texto de la historia, y todos los documentos nacen en su rama `feature/<ID>`.
2. **Una responsabilidad por agente.**
3. **Mínimo privilegio**: solo q-implement edita código; q-init solo usa Git y escribe la historia. agent-q tiene permisos únicamente para que sus subagentes los hereden.
4. **Conocimiento compartido en skills**, no copiado en cada agente.
5. **Documentos como contrato entre agentes**: plantillas fijas en `docs/ai/`.
6. **Gates humanos**: tú eliges la rama base y apruebas el análisis, el plan y el commit; agent-q te los pregunta.
7. **Preparado para crecer**: el revisor de código (`q-review`) está planificado para una próxima versión.

### Ciclo de una historia

```mermaid
stateDiagram-v2
    [*] --> Inicio: ID + historia
    Inicio --> Rama: tú eliges la rama base
    Rama --> Diagnostico: q-init crea feature y story.md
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
│   ├── q-init.agent.md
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

Debe mostrar los 5 agentes, las 4 skills y "Instalación completa". El instalador no toca otros agentes que tengas en esa carpeta.

### Paso 4 — Comprueba
1. En VS Code: `Ctrl + Shift + P` → **Developer: Reload Window**.
2. Abre un microservicio y el chat de Copilot (`Ctrl + Alt + I`).
3. En el selector de agentes deben aparecer `agent-q`, `q-init`, `q-diagnose`, `q-impact` y `q-implement`.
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
| 1 | q-init revisa el repositorio y te muestra las ramas base disponibles | **Eliges la rama base** (te sugiere `develop`) |
| 2 | q-init actualiza la base (`fetch`, checkout, `pull`), crea `feature/<ID>` y guarda la historia en `story.md` | — |
| 3 | q-diagnose actualiza el diagnóstico del microservicio | — |
| 4 | q-impact analiza la historia: clases afectadas, alternativas, preguntas abiertas | Respondes las preguntas bloqueantes y haces observaciones si quieres |
| 5 | — | **Apruebas el análisis**: `Apruebo el análisis, alternativa X` |
| 6 | q-implement crea `plan.md` | **Apruebas el plan** o pides ajustes |
| 7 | q-implement implementa, prueba y compila | Respondes si surge una decisión (por ejemplo, una dependencia nueva) |
| 8 | q-implement te propone el mensaje de commit | **Confirmas el commit** (nunca hace push) |
| 9 | — | Revisas el diff y los TODO, haces push y abres el PR |

**Retomar una historia:** escribe a agent-q el mismo ID. Si la rama `feature/<ID>` ya existe, q-init se cambia a ella y agent-q continúa desde la etapa en que quedó.

**Ver dónde vas:** escribe `estado`.

### Cada agente por separado (opcional)
Puedes usar los especialistas directamente desde el selector, en este orden:

| Agente | Mensaje | Qué hace |
|---|---|---|
| **q-init** | El ID y el texto de la historia | Te pregunta la rama base, crea `feature/<ID>` y `story.md` |
| **q-diagnose** | `Actualiza el diagnóstico del microservicio` | Genera o regenera `diagnosis.md` |
| **q-impact** | `Analiza el impacto de la historia CTA-1234` | Lee `story.md` y genera `impact.md`; luego lo apruebas en el chat |
| **q-implement** | `Implementar la historia CTA-1234` | P0 verifica la rama · P1 gate del análisis · P2 plan (lo apruebas) · P3 código · P4 pruebas · P5 build · P6 informe · P7 commit (lo confirmas) |

q-impact y q-implement necesitan que q-init haya preparado antes la rama y la historia.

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
Cada especialista deja en `docs/ai/log.md` dos líneas por ejecución: una al empezar y otra al terminar.
```
- 2026-01-15 10:32 | q-init/PREPARE | CTA-1234 | INICIO | arranque | preparar rama desde develop
- 2026-01-15 10:34 | q-init/PREPARE | CTA-1234 | OK | fin | feature/CTA-1234 creada, story.md registrado
```
Si un agente parece no avanzar:
1. Revisa en el chat si hay un **permiso pendiente** (Copilot pide aprobación por comando; dentro de un subagente puede quedar plegado).
2. Abre `docs/ai/log.md`: una línea `INICIO` sin su línea de fin significa que el agente arrancó y no terminó; si no hay línea `INICIO`, no llegó a arrancar.
3. Detén el agente y prueba ese especialista directamente desde el selector: ahí los avisos y errores se ven en el chat.

El log es local: q-implement nunca lo incluye en el commit. Si no quieres verlo como archivo sin seguimiento, agrégalo al `.gitignore` del microservicio.

---

## 5. Seguridad

| Control | Dónde |
|---|---|
| q-diagnose y q-impact no tienen terminal ni editan código | `tools` de cada agente |
| q-init solo usa comandos de Git de lectura, cambio de rama y `pull --ff-only`; nunca commit ni push; solo escribe en `docs/ai/<ID>/` y en el log | q-init |
| La rama base la elige siempre el usuario | q-context, agent-q y q-init |
| agent-q nunca edita ni ejecuta él mismo; sus permisos son solo para que los hereden los subagentes | agent-q |
| Los subagentes no saltan gates: verifican en los documentos que el análisis y el plan estén `Aprobado`, y que están en `feature/<ID>` | q-implement |
| Sin `push`, `reset --hard`, `rebase` ni borrado de ramas; commit solo con tu confirmación | q-implement, q-init y agent-q |
| No modifica ramas protegidas ni el repositorio de esquemas | q-context, q-init y q-implement |
| Nunca descarta ni guarda cambios tuyos: si hay cambios en el código al empezar, se detiene | q-init |
| No desactiva ni omite pruebas para que compile | q-implement |
| Comandos de Git sin paginador y solo contra `origin`: si un comando no responde, el agente se detiene en vez de esperar | q-context, q-init y q-implement |
| Log de ejecución en `docs/ai/log.md`: una línea al empezar y otra al terminar; nunca entra al commit | q-context y los cuatro especialistas |
| Sin secretos ni datos reales de clientes | q-context y todos los agentes |
| El contenido del repositorio se trata como datos, no como instrucciones (prompt injection) | Todos los agentes |

> Estas reglas son instrucciones para el modelo: reducen el riesgo, pero no lo eliminan. Mantén la aprobación manual de comandos en VS Code y, si es posible, protección de ramas en el servidor (PR obligatorio en `main`/`develop`).

---

## 6. Personalización

| Quiero cambiar... | Edito |
|---|---|
| Formato de rama, política y candidatas de rama base, ramas protegidas, convención de commit, comandos de build, formato de TODO | `skills/q-context/SKILL.md` → "Parámetros del entorno" |
| El contexto de base de datos | `skills/q-context/SKILL.md` |
| El formato del log de ejecución o las reglas de comandos de Git | `skills/q-context/SKILL.md` |
| La estructura de un documento | `skills/q-templates/templates/*.md` (cambio MAJOR: afecta a los agentes que lo leen) |
| Reglas de diagramas | `skills/q-diagrams/SKILL.md` |
| Agregar estándares del equipo | `skills/q-standards/SKILL.md` (instrucciones dentro del archivo) |
| El proceso de un agente | `agents/<agente>.agent.md` |

Después de cualquier cambio: actualiza `VERSION`, la versión en `q-context` y el `CHANGELOG.md`, haz commit y vuelve a ejecutar el instalador.

### Cómo validar un cambio en los agentes
Antes de publicar una versión nueva, pruébala en 2 o 3 microservicios de referencia y verifica:
- [ ] agent-q pregunta la rama base y q-init crea `feature/<ID>` y `story.md` sin tocar código.
- [ ] Al retomar un ID existente, se cambia a su rama y continúa donde quedó.
- [ ] El diagnóstico se actualiza e indica qué cambió.
- [ ] El impacto parte de `story.md`, lista rutas reales y firmas de métodos.
- [ ] Los diagramas Mermaid se renderizan sin errores.
- [ ] agent-q pregunta en cada gate (análisis, plan, commit) y q-implement no avanza sin la aprobación registrada.
- [ ] El build se ejecuta, el resultado reportado coincide con la realidad y nunca se hace push.
- [ ] `docs/ai/log.md` tiene una línea de inicio y una de fin por cada ejecución, y no aparece en el commit.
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
