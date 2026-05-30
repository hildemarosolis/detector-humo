# detector-humo

> Skill para Claude Code que pasa los reels virales sobre herramientas de IA por un filtro escéptico estructurado. El antídoto contra el FOMO de instalar todo lo que sale en TikTok.

## El problema

Cada semana sale un reel diciendo que tal plugin / skill / MCP "te va a cambiar la vida". Lo instalas. No lo usas. Pasa otra semana. Otro reel. Otra instalación. Tu Claude Code termina lleno de cosas que no aportan, gastando tokens y robando atención.

## Qué hace esta skill

Le pegas la transcripción de un reel y te devuelve:

1. **Veredicto con semáforo** — 🟢 REAL · 🟡 MIXTO · 🔴 HUMO
2. **Claims verificados** — busca el repo real, mira último commit, contrasta lo que dice el reel con la evidencia
3. **Lo que el reel NO te dice** — costos en tokens, prerequisitos, alternativas que ya tienes
4. **Recomendación accionable** — INSTALAR / SANDBOX / PASA
5. **Una pregunta de auto-check** antes de instalar nada

Todo en menos de 400 palabras. Sin adulación, sin sarcasmo gratuito, en español directo.

## Instalación

### Opción A — Skill global (recomendada)

```bash
git clone https://github.com/<tu-usuario>/detector-humo.git ~/.claude/skills/detector-humo
```

Reinicia Claude Code y ya puedes invocar `/detector-humo` desde cualquier sesión.

### Opción B — Skill por proyecto

```bash
cd tu-proyecto
mkdir -p .claude/skills
git clone https://github.com/<tu-usuario>/detector-humo.git .claude/skills/detector-humo
```

Solo estará disponible en ese proyecto.

## Uso

Pega la transcripción del reel después del comando:

```
/detector-humo

[aquí pegas el texto del reel — típicamente 100-800 palabras]
```

O al revés: pega primero la transcripción y luego invoca `/detector-humo`.

## Ejemplos

Tres casos reales procesados de principio a fin — input crudo → análisis → veredicto. Uno por cada color del semáforo, para que veas cómo discrimina la skill:

| Color | Caso | Patrón que ilustra |
|---|---|---|
| 🟢 REAL | [Tres pasos para sacar tus API keys del frontend](examples/ejemplo-verde-api-keys.md) | Contenido técnico real, sin gating, accionable hoy |
| 🟡 MIXTO | [Everything Claude Code (Affaan Mustafa)](examples/ejemplo-ecc.md) | Herramienta real pero el reel exagera; vale sandbox |
| 🔴 HUMO | [La "pregunta mágica" que arregla tu IA](examples/ejemplo-rojo-content-gating.md) | Content gating puro — promesa sin entrega, "sígueme para saber" |

Cada ejemplo incluye al final una sección **"Patrón a reconocer"** con las señales visuales del tipo de reel, para que aprendas a identificarlos antes de pegarlos al detector.

## Reglas internas (por qué confiar en el veredicto)

- **Verificación obligatoria**: la skill no emite veredicto sin buscar al menos un claim contra evidencia real (GitHub, docs oficiales, último commit).
- **Corrección de nombres**: las transcripciones de voz a texto destrozan nombres ("cloth coat" = Claude Code, "Tropic" = Anthropic, "KitKop" = GitHub). La skill los corrige antes de analizar.
- **Humo automático**: si la transcripción no menciona nada verificable (solo "te va a explotar la mente"), veredicto 🔴 directo.
- **Sin adulación**: cero "¡qué interesante reel!". Tono directo, español neutro.

## Roadmap

- [ ] v0.1 — versión inicial (esta).
- [ ] v0.2 — añadir evals automáticos con 10 transcripciones reales etiquetadas.
- [ ] v0.3 — soporte opcional para pasar URL del video y que la skill lo descargue y transcriba.
- [ ] v0.4 — modo batch: analizar varios reels en serie y devolver tabla comparativa.

## Contribuir

Si tienes una transcripción de reel real (✅ instalado, ❌ humo, 🟡 mixto), abre un PR añadiéndola a `examples/`. Cuantos más casos reales, mejor entrenamos los evals.

## Licencia

MIT — ver [LICENSE](LICENSE).

## Autor

Hildemaro Solís — primer repo público. Si esta skill te ahorra una instalación que no ibas a usar, ya cumplió.
