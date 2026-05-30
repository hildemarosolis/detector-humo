# Ejemplo: "Everything Claude Code" (Affaan Mustafa)

Caso real procesado con `/detector-humo`. Sirve como referencia del formato esperado y nivel de detalle.

---

## Input (transcripción cruda del reel)

> "Bro, esto es lo más bestia que he visto este año en clot code. Se llama Everything Cloth Coat, ECC, lo hizo Afán Mustafa, un ex ingeniero de Tropic. Te juro que es brutal, te trae más de 30 skills listas, subagentes, comandos custom, todo en un solo plugin. Lo instalas en 30 segundos desde GitHub, get hub, perdón, y ya. Tienes un equipo de senior engineers dentro de tu terminal. Deja de usar cursor, deja de pagar por copilot, esto te lo da todo gratis. Yo lo instalé ayer y mi productividad explotó. Si no lo tienes ya estás atrás. Link en bio."

---

## Output esperado (lo que la skill devuelve)

## Veredicto: 🟡 MIXTO

**Herramienta(s) identificada(s):** Everything Claude Code (ECC) — `github.com/affaan-m/ECC` · autor: Affaan Mustafa

## Qué dice el reel
- ECC trae 30+ skills, subagentes y comandos en un plugin único de Claude Code.
- El autor es ex-ingeniero de Anthropic.
- Reemplaza a Cursor y Copilot. Instalación en 30 segundos.

## Verificación
- **"30+ skills en un plugin"** → Cierto. El repo existe y agrupa skills, subagentes y slash commands. Hay piezas útiles concretas: `continuous-learning-v2`, `typescript-reviewer`, `e2e-runner`, comandos `/instinct`.
- **"Ex-ingeniero de Anthropic"** → No verificable de forma sólida. El perfil público no lo confirma. Irrelevante para el valor del plugin de todos modos.
- **"Reemplaza Cursor y Copilot"** → Falso. Cursor es un IDE completo; ECC es un conjunto de skills para Claude Code CLI. Categorías distintas, no se sustituyen.
- **"Instalación en 30 segundos"** → Exagerado. Es `claude plugin marketplace add` + reinicio, sí, pero hay que entender qué skills se cargan y cuánto contexto consumen siempre que estén activas.

## Lo que NO te dice
- **Costo en tokens**: cargar 30 skills siempre en contexto consume ~2-3k tokens por sesión aunque no las uses. Multiplicado por sesiones diarias, suma.
- **Solapamiento**: varias skills duplican lo que ya hay en `agent-skills` oficial de Anthropic (review, plan, build). Si ya tienes esa, parte de ECC es redundante.
- **Mantenimiento**: el repo es de un solo autor. Riesgo si lo abandona.
- **Selectivo > total**: lo más útil de ECC son 3-4 piezas concretas, no las 30. Se pueden cherry-pickear sin instalar el paquete entero.

## Recomendación
**PROBAR EN SANDBOX** — instala en un proyecto de prueba, identifica 2-3 piezas que de verdad uses esta semana, y luego decide si vale meterlas individualmente a tu setup global. No instales el paquete completo.

## Pregunta antes de instalar
¿Qué problema concreto de tu trabajo de esta semana resuelve ECC que tu setup actual (Claude Code base + agent-skills) no cubra ya?
