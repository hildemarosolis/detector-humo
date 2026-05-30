# Ejemplo 🟢 REAL: "Tres pasos para sacar tus API keys del frontend"

Caso real procesado con `/detector-humo`. Este es el contraejemplo: **educación técnica real, sin gating, sin pitch de herramienta**. El reel entrega los tres pasos completos en el video, los claims son verificables contra OWASP, y la información es accionable.

---

## Input (transcripción cruda del reel)

> "CAP. TE DIJE QUE ABRIERAS TU F12 Y BUSCARAS POR LA PALABRA SI ENCONTRASTE TU METIDA EN LLAVE DEL FUAN ESTE VIDEO ES PARA TI SI NO QUÉDATE QUE EL CONOCIMIENTO NO PESA Y ESTE PUEDE SER UN EXCELENTE NICHO SI TUVISTE TU EBI EN EL EFRAIN QUIERE DECIR QUE TODO EL QUE VISITÓ TU SITIO TAMBIÉN LAS VIO Y ESO NO ES UN PEQUEÑO ERROR ESO ES ES UNA PUERTA ABIERTA PERO TE ENSEÑO CÓMO CERRARLA TRES PASOS PASO NÚMERO NÚMERO 11 MUEVE TODAS TUS CREDENCIALES DEL EFRAIN MUEVE TODOS TUS SECRETOS AL SERVIDOR NO EN EL CÓDIGO NO ES UN ARCHIVO DE CONFIGURACIÓN QUE SE MANDA AL NAVEGADOR Y MUCHO MENOS A TU ARCHIVO .ENV QUE TÚ ESTÁS SUBIENDO SOLAMENTE EN EL SERVIDOR. VERCEL TIENE VARIABLES ENV, RAILWAY TIENE VARIABLES DE ENTORNO, TODOS TIENEN VARIABLES AHÍ EN LAS VARIABLES DE ENVIRONMENT Y BÓRRALAS DEL NAVEGADOR. PASO NÚMERO 2: CREA UN API ROUTE O UN BACKEND. NO DEBERÍAS LLAMAR DIRECTAMENTE A OPENAI USANDO UNA LLAMADA DESDE EL FRONTEND, LLAMA A TU SERVIDOR Y TUS SERVIDOR LLAMA A LAS APIs EXTERNAS. O SEA AHORA TUS KEYS VIVEN EN EL SERVIDOR, NUNCA EN UN ARCHIVO. POCAS LÍNEAS DE CÓDIGO Y TUS SECRETOS DEJAN DE ESTAR PÚBLICOS. PASO NÚMERO TRES SÚPER IMPORTANTE: CAMBIA CADA KEY QUE ALGUNA VEZ ESTUVO EN EL FRONTEND. AUNQUE YA LA MOVISTE, AUNQUE PIENSES QUE NADIE LAS VIO, AUNQUE SÓLO ESTUVIERON 5 MINUTOS. INTERNET TIENE MEMORIA Y LOS BOTS TAMBIÉN. SI ALGUNA VEZ ESTUVO EN EL FRONTEND CONSIDÉRALA COMPROMETIDA. VE A OPENAI, VE A ANTHROPIC, VE A CUALQUIER SERVICIO EXTERNO QUE ESTÉ UTILIZANDO, GENERA KEYS NUEVAS, VARIABLES DE ENVIRONMENT Y ELIMINA LAS ANTERIORES. PORQUE SIMPLEMENTE MOVERLAS NO ES SUFICIENTE, YA FUERON EXPUESTAS, HAY QUE ELIMINARLAS. CON ESTO SOLUCIONAMOS EL ERROR QUE TENÍAMOS CON LAS VARIABLES PÚBLICAS. HONESTO, CUÁNTAS TODAVÍA TÚ TIENES VIVIENDO EN EL FRONTEND. ESTE ES EL SEGUNDO VIDEO DE LA SERIE VIBE CODING."

---

## Output (lo que devuelve la skill)

## Veredicto: 🟢 REAL

**Tipo de contenido:** No es un tool pitch — es **educación técnica real sobre seguridad de API keys**. Sin lead magnet, sin CTA gated, sin "sígueme para saberlo". El reel entrega los 3 pasos completos.

## Cleanup de transcripción
"F12 / llave del FUAN / EBI en el EFRAIN" → buscar `key` en DevTools / API key en el frontend · "VAQUEN" → backend · "OPEN O ABA" → OpenAI · "VARIABLES ENVY / TRAIGO" → variables de entorno (Vercel, Railway) · "ZEIDA" → expuesta · "serie BAILO" → serie "vibe coding"

## Qué dice el reel
- Si tu API key está en el frontend, todo visitante la vio. Es una puerta abierta.
- **Paso 1:** mueve credenciales al servidor (variables de entorno en Vercel/Railway/etc.), nunca al bundle del navegador ni a `.env` versionado.
- **Paso 2:** crea un API route / backend que actúe de proxy. El frontend llama a tu server, tu server llama a OpenAI/Anthropic.
- **Paso 3 (el clave):** **rota cada key que alguna vez estuvo expuesta**, aunque solo fueran 5 minutos. Internet tiene memoria; los bots scrapean.

## Verificación
- **"Keys en frontend = expuestas a todos"** → Cierto. Cualquier JS público es leíble por cualquier visitante en DevTools. Esto es OWASP básico, no opinión.
- **"Usa un API route como proxy"** → Cierto. Patrón estándar en Next.js (API routes), SvelteKit (server endpoints), Express. Es la forma correcta de consumir LLM APIs desde el frontend.
- **"Si estuvo expuesta, rótala aunque la hayas movido"** → Cierto y crítico. Las keys filtradas se scrapean, se venden, y los bots las prueban dentro de minutos. Mover no basta — hay que regenerar.

## Lo que NO te dice (pero aplica)
- **Esto le pasa hasta a desarrolladores experimentados.** Hace una semana, instalando un MCP, una API key apareció en stdout del propio CLI — bastó un comando con output mal manejado para exponerla. La lección del reel coincide al 100% con incidentes reales.
- **Aplica esto a cualquier app en producción**. `git log -p | grep -i "sk_live\|sk-ant\|service_role"` te muestra si alguna vez estuvieron commiteadas.
- **Herramientas gratis para auditar:** GitHub Secret Scanning (built-in en repos privados), y `trufflehog` para escanear localmente.

## Recomendación
**INSTALAR YA** — aquí "instalar" significa **aplicar los 3 pasos esta semana** en tus repos en producción.

## Pregunta antes de actuar
¿Cuándo fue la última vez que revisaste si hay alguna API key en el bundle de cliente de tus apps en producción? Si la respuesta es "nunca" o "no me acuerdo", esa es tu tarea del fin de semana.

---

## Patrón a reconocer

Este es el caso de manual de **contenido técnico real**. Señales positivas:

| Señal | Cómo se ve |
|---|---|
| Entrega los pasos en el video | Los 3 pasos están completos, no gated |
| Claims verificables | OWASP, doc oficial de Next.js, papers de Secret Scanning |
| Sin tool pitch | No vende ningún plugin, MCP ni curso |
| CTA inocuo | "Este es el segundo video de la serie" — no pide follow, comment, ni DM |
| Acción inmediata | Lo puedes aplicar hoy mismo sin instalar nada |

Cuando un reel cumple las 5 señales, vas con la regla 🟢 INSTALAR YA — pero recuerda que "instalar" aquí significa **aplicar**, no necesariamente correr un comando.
