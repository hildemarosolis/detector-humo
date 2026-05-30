---
name: detector-humo
description: Analiza transcripciones de reels, videos cortos o publicaciones de redes sociales (TikTok, Instagram, YouTube Shorts, X) que promocionan skills, plugins, MCPs, agentes o herramientas de Claude Code / IA como "soluciones mágicas". Devuelve un veredicto con semáforo (🟢 REAL · 🟡 MIXTO · 🔴 HUMO), claims verificados contra evidencia real (repos en GitHub, docs oficiales, último commit), costos ocultos que el reel omite, y una recomendación accionable (instalar, sandbox, pasar). Úsala SIEMPRE que el usuario pegue una transcripción de un reel viral sobre IA/herramientas, diga "mira lo que vi", "dicen que esto es brutal", "esto te cambia la vida", "me salió este reel", "vale la pena instalar X", o invoque /detector-humo. Si la transcripción cita herramientas concretas pero el reel es puro hype motivacional, también dispara. Es el antídoto contra el FOMO de instalar todo lo que sale en redes.
---

# detector-humo

Skill para pasar transcripciones de reels virales sobre herramientas de IA por un filtro escéptico estructurado. El objetivo es que el usuario deje de instalar cosas por FOMO y solo invierta tiempo en lo que de verdad encaja con su stack.

## Cuándo se activa

- El usuario invoca `/detector-humo` y pega una transcripción.
- El usuario pega un bloque de texto que claramente es transcripción de un reel/short (frases tipo "te va a cambiar la vida", "instala YA", "nadie te dice esto") y pide opinión.
- El usuario menciona un nombre raro de herramienta que parece mal transcrito (`cloth coat`, `Tropic`, `KitKop`, `Long MV 89`) y pregunta si es real.

## Filosofía

La mayoría de reels sobre IA siguen un patrón: una promesa enorme, una herramienta poco conocida, un CTA urgente, cero mención de costos. El trabajo de esta skill no es destruir todo, sino **separar la señal del humo** con evidencia, no con sarcasmo.

Tres niveles de veredicto:

| Semáforo | Significado |
|---|---|
| 🟢 REAL | Los claims principales se sostienen con evidencia. La herramienta existe, está mantenida, encaja con casos de uso reales. |
| 🟡 MIXTO | La herramienta es real pero el reel exagera. Vale probarla en sandbox antes de meterla a producción. |
| 🔴 HUMO | Claims falsos, herramienta abandonada, o el reel es puro motivacional sin nada verificable. |

## Workflow

### Paso 1 — Limpieza de transcripción

Antes de analizar, corregir nombres mal transcritos. Errores comunes que el modelo de voz a texto introduce:

| Lo que dice la transcripción | Lo que probablemente es |
|---|---|
| cloth coat, clot code, claudio | Claude Code |
| Tropic | Anthropic |
| KitKop, Get Hub | GitHub |
| Cursor IA, Cursor AI | Cursor |
| Long MV 89, Loon Mv | luongnv89 (handle de GitHub) |
| VimTo, Vim toh | Addy Osmani (en algunos casos) |
| Sunny Chat, Senit Chat | zenith.chat |
| Afan, Afán | Affaan (Affaan Mustafa) |

Si el reel menciona algo que no reconoces, búscalo (WebSearch). No asumas que es inventado.

### Paso 2 — Extraer claims

Aislar 2-4 afirmaciones concretas que se puedan verificar. Ejemplos:
- "Este plugin tiene 30 skills listas para usar."
- "Es de un ex-ingeniero de Google."
- "Te ahorra 10 horas a la semana."
- "Reemplaza a Cursor / Copilot / etc."

Ignora todo lo que sea motivacional puro ("vas a explotar tu productividad"). Eso no se verifica, se descarta.

### Paso 3 — Verificación obligatoria

**Antes de emitir veredicto, verifica al menos UN claim contra evidencia real.** Esto no es opcional.

Si el reel menciona un repo o herramienta:
- Busca el repo en GitHub (WebFetch o WebSearch).
- Anota: stars, último commit, número de issues abiertas, si tiene README serio.
- Si la herramienta es un MCP o plugin: ¿tiene documentación de instalación clara?
- Si dice "lo usan en Google/Meta/etc.": busca evidencia. Casi nunca existe.

Si **no hay nada verificable** en la transcripción (puro humo motivacional, sin nombres, sin URLs, sin nada que se pueda googlear) → veredicto automático 🔴 HUMO con razón explícita: "no hay claim verificable".

### Paso 4 — Costos ocultos

Lo que los reels casi nunca dicen y tú debes señalar si aplica:

- **Tokens / costo en API** — algunos plugins meten miles de tokens al contexto siempre que estén instalados.
- **Setup real** — ¿requiere VPS, Docker, API keys de pago, cuenta en otro servicio?
- **Mantenimiento** — ¿último commit hace 8 meses? ¿issues sin responder?
- **Alternativa ya nativa** — muchas veces lo que el reel vende ya existe gratis en Claude Code base, en Cursor, o en una skill que el usuario ya tiene.
- **Lock-in** — ¿te ata a un servicio externo cerrado?

### Paso 5 — Recomendación

Una sola línea:
- **INSTALAR YA** — solo si es 🟢 y encaja con un caso de uso real del usuario.
- **PROBAR EN SANDBOX** — si es 🟡; sugerir un test concreto y un criterio de éxito ("si en 3 días no lo usaste, desinstala").
- **PASA** — si es 🔴, con la razón concreta en una frase.

### Paso 6 — Pregunta de auto-check

Cierra siempre con UNA sola pregunta dirigida al usuario antes de instalar. Ejemplos según el caso:

- "¿Vas a usar esto al menos 3 veces esta semana?"
- "¿Qué problema concreto de tu stack resuelve que no tengas ya cubierto?"
- "¿Tienes el tiempo para mantener una herramienta más esta semana?"
- "¿Esto sustituye algo que ya tienes, o se suma?"

Esa pregunta es el verdadero filtro. Si el usuario no puede responderla con un ejemplo concreto, pasa.

## Formato de salida (fijo)

ALWAYS usa exactamente esta estructura. Sin desviaciones. Máximo 400 palabras totales.

```
## Veredicto: [🟢 REAL | 🟡 MIXTO | 🔴 HUMO]

**Herramienta(s) identificada(s):** [nombres corregidos, con link al repo si lo encontraste]

## Qué dice el reel
- [claim 1 en una línea]
- [claim 2 en una línea]
- [claim 3 en una línea]

## Verificación
- **[Claim 1]** → [Cierto / Exagerado / Falso]. Evidencia: [stars, último commit, doc oficial, etc.]
- **[Claim 2]** → [Cierto / Exagerado / Falso]. Evidencia: [...]
- **[Claim N]** → [...]

## Lo que NO te dice
- [costo, prerequisito, alternativa nativa, o pega oculta]
- [otro punto, si aplica]

## Recomendación
**[INSTALAR YA | PROBAR EN SANDBOX | PASA]** — [una frase explicando por qué]

## Pregunta antes de instalar
[Una sola pregunta concreta que el usuario debe responderse antes de seguir]
```

## Reglas de tono

- Español neutro. Directo. Sin emojis salvo el semáforo del veredicto.
- Sin adulación ("¡qué buena pregunta!", "interesante reel"). Cero.
- Sin sarcasmo gratuito tampoco. Esto es análisis, no comedia.
- Cuando un claim sea falso, decir falso. Cuando sea cierto, decir cierto. Sin matizar para quedar bien.
- Si el reel viene de un creador conocido (Addy Osmani, Affaan Mustafa, etc.), no le tengas miedo. La autoridad no convierte humo en señal.

## Lo que esta skill NO hace

- No transcribe video. El input es texto ya transcrito.
- No instala nada. Solo evalúa.
- No compara más de una herramienta a la vez. Un reel → un veredicto.
- No da el veredicto sin haber buscado evidencia. Si no se puede buscar (sin WebSearch disponible), avisar al usuario y degradar a "análisis parcial sin verificación externa".

## Ejemplo de uso

Ver `examples/ejemplo-ecc.md` para una transcripción real (reel de Affaan Mustafa sobre "Everything Claude Code") procesada de principio a fin.
