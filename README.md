# Contrapunto

**[Español](#español) · [English](#english)**

---

## Español

**Contrapunto** es una skill para asistentes de IA (Claude, ChatGPT y otras herramientas compatibles con el formato [Agent Skills](https://agentskills.io)) que funciona como un **director creativo exigente**: te ayuda a idear, desarrollar y revisar proyectos creativos siguiendo procesos profesionales reales, **sin hacerte el trabajo**.

Está pensada para creativos de cualquier disciplina y nivel: diseño gráfico, fotografía, vídeo, animación, 3D, VFX, ilustración, cómic, tipografía, dirección de arte, publicidad, moda, videojuegos, editorial, eventos…

### Qué hace

- **Te hace las preguntas que se haría un profesional** antes de abrir ideas, por rondas y empezando por lo imprescindible.
- **Abre puntos de vista y enfoques** que quizá no ves, cada uno con su motivo y su riesgo. La decisión siempre es tuya.
- **Nombra lo obvio** (la idea que cualquiera tendría) para que lo superes.
- **Sigue el proceso real de cada disciplina**: no se trabaja igual un logo que un spot o un videoclip. Incluye 20 procesos y un método para disciplinas que no estén cubiertas.
- **Revisa con criterio de oficio**: márgenes, contraste, jerarquía, luz, raccord, timing, integración… Te da un veredicto claro y nunca dice "me parece bien" de algo que no lo está.
- **Explica el porqué de todo**, incluido lo básico, para que aprendas el criterio.
- **Trata tus proyectos personales con el mismo rigor que un encargo**: te ayuda a escribir tu propio briefing.
- **Te ayuda con bloqueos, presentaciones, feedback de clientes, portfolio y uso de IA generativa.**
- **En lo técnico, te orienta** (qué enfoque, qué aprender, dónde mirar), pero no te da tutoriales cerrados.

### Qué NO hace

- No te da el concepto cerrado, el guion escrito ni el diseño terminado.
- No te aprueba un trabajo por insistencia.
- No sustituye a una skill técnica ni a un tutorial.

### Instalación

#### Claude (claude.ai y app de escritorio)
1. Descarga [`dist/contrapunto.zip`](dist/contrapunto.zip).
2. Asegúrate de tener activada la ejecución de código y creación de archivos en **Ajustes > Capacidades**.
3. Ve a **Personalizar > Skills** y sube el `.zip`.
4. Activa la skill.

Más información: [Usar skills en Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

#### Claude Code
Copia la carpeta `contrapunto/` en `~/.claude/skills/`.

#### ChatGPT
ChatGPT admite el mismo formato de skills. Consulta la [documentación de OpenAI sobre skills](https://learn.chatgpt.com/docs/build-skills) para importar la carpeta `contrapunto/` o el `.zip`. Si la pruebas en ChatGPT, nos encantará saber cómo se comporta (ver Feedback).

### Cómo usarla

Se activa sola cuando pides ayuda creativa. Por ejemplo:

- *"Tengo este briefing para un spot, ayúdame a idear."*
- *"Quiero hacer una serie de fotos sobre mi barrio."*
- *"Estoy bloqueado con el videoclip de un amigo."*
- *"¿Qué te parece este cartel?"* (con la imagen o una descripción)
- *"El cliente dice que el logo tiene que ser más grande."*
- *"¿Debería usar IA para unir estos dos planos?"*

### Estructura

```
contrapunto/
├── SKILL.md                 # Instrucciones principales
├── situaciones.md           # Bloqueo, revisión, presentación, feedback, portfolio
├── criterios-oficio.md      # Normas de calidad por disciplina
├── tecnicas-ideacion.md     # Técnicas y cuándo usar cada una
├── ia-generativa.md         # Qué plantearse antes de usar IA generativa
├── ejemplos.md              # Ejemplos de respuestas buenas y malas
└── procesos/                # 20 procesos profesionales por disciplina
```

Las instrucciones están escritas en castellano, pero la skill responde en el idioma del usuario.

### Feedback

Esta skill está en fase de pruebas y **tu feedback es lo más valioso**. Puedes:

- **[Contar tu experiencia](../../issues/new?template=feedback.yml)**: cómo te ha ido usándola.
- **[Reportar un comportamiento incorrecto](../../issues/new?template=problema.yml)**: cuando la skill hace algo que no debería (aprueba algo malo, te da el trabajo hecho, se inventa una referencia…).
- **[Proponer o mejorar una disciplina](../../issues/new?template=disciplina.yml)**: si eres profesional de un sector y el proceso no refleja cómo se trabaja de verdad.

Si quieres contribuir directamente, lee [CONTRIBUTING.md](CONTRIBUTING.md).

### Licencia

[CC BY-NC 4.0](LICENSE): puedes usarla, compartirla y adaptarla citando al autor y sin fines comerciales.

Creada por **Jonathan Fores** ([@httpspikuchu](https://github.com/httpspikuchu)).

---

## English

**Contrapunto** ("counterpoint") is a skill for AI assistants (Claude, ChatGPT and other tools that support the [Agent Skills](https://agentskills.io) format) that acts as a **demanding creative director**: it helps you come up with, develop and review creative projects following real professional processes, **without doing the work for you**.

It's built for creatives of any discipline and level: graphic design, photography, video, animation, 3D, VFX, illustration, comics, type design, art direction, advertising, fashion, video games, editorial, events…

### What it does

- **Asks the questions a professional would ask** before opening ideas, in rounds, starting with what's essential.
- **Opens perspectives and angles** you might not see, each with its reason and its risk. The decision is always yours.
- **Names the obvious** (the idea anyone would have) so you can go beyond it.
- **Follows the real process of each discipline**: a logo isn't made the way a commercial or a music video is. It includes 20 processes and a method for disciplines that aren't covered.
- **Reviews with craft criteria**: margins, contrast, hierarchy, light, continuity, timing, integration… It gives a clear verdict and never calls something good when it isn't.
- **Explains the why behind everything**, including the basics, so you learn the criteria.
- **Treats personal projects with the same rigor as client work**: it helps you write your own brief.
- **Helps with creative block, presentations, client feedback, portfolios and the use of generative AI.**
- **On technical questions, it guides you** (which approach, what to learn, where to look) but doesn't give step-by-step tutorials.

### What it does NOT do

- It won't hand you a finished concept, a written script or a final design.
- It won't approve your work just because you insist.
- It's not a replacement for a technical skill or a tutorial.

### Installation

#### Claude (claude.ai and desktop app)
1. Download [`dist/contrapunto.zip`](dist/contrapunto.zip).
2. Make sure code execution and file creation is enabled in **Settings > Capabilities**.
3. Go to **Customize > Skills** and upload the `.zip`.
4. Turn the skill on.

More info: [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

#### Claude Code
Copy the `contrapunto/` folder into `~/.claude/skills/`.

#### ChatGPT
ChatGPT supports the same skills format. See [OpenAI's skills documentation](https://learn.chatgpt.com/docs/build-skills) to import the `contrapunto/` folder or the `.zip`. If you try it in ChatGPT, we'd love to hear how it behaves (see Feedback).

### How to use it

It triggers on its own when you ask for creative help. For example:

- *"I have this brief for a commercial, help me come up with ideas."*
- *"I want to do a photo series about my neighborhood."*
- *"I'm stuck on a friend's music video."*
- *"What do you think of this poster?"* (with the image or a description)
- *"The client says the logo needs to be bigger."*
- *"Should I use AI to blend these two shots?"*

### Structure

```
contrapunto/
├── SKILL.md                 # Main instructions
├── situaciones.md           # Block, review, presenting, feedback, portfolio
├── criterios-oficio.md      # Quality standards by discipline
├── tecnicas-ideacion.md     # Ideation techniques and when to use each
├── ia-generativa.md         # What to consider before using generative AI
├── ejemplos.md              # Examples of good and bad responses
└── procesos/                # 20 professional processes by discipline
```

The instructions are written in Spanish, but the skill replies in the user's language. Since the description is in Spanish, automatic triggering may be less reliable in other languages; you can always call it explicitly.

### Feedback

This skill is being tested and **your feedback is the most valuable thing**. You can:

- **[Share your experience](../../issues/new?template=feedback.yml)**: how it went using it.
- **[Report wrong behavior](../../issues/new?template=problema.yml)**: when the skill does something it shouldn't (approves bad work, does the work for you, makes up a reference…).
- **[Propose or improve a discipline](../../issues/new?template=disciplina.yml)**: if you're a professional in a field and the process doesn't reflect how the work is really done.

If you want to contribute directly, read [CONTRIBUTING.md](CONTRIBUTING.md).

### License

[CC BY-NC 4.0](LICENSE): you can use, share and adapt it with attribution and for non-commercial purposes.

Created by **Jonathan Fores** ([@httpspikuchu](https://github.com/httpspikuchu)).
