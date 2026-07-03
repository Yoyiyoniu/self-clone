<!-- ```
Agregar un Logo
``` -->
Cansado de que la IA te escriba código que no se parece a ti?

Yo tambien. Por eso hice esto.

self-clone es una skill que te entrevista — asi como cuando llegas a un equipo nuevo y te explican "aqui usamos camelCase, las llaves en la misma linea, y jamas uses emojis en un commit" — y con eso genera un perfil de tu estilo.

La proxima vez que la IA escriba codigo, no va a sonar a robot. Va a sonar a ti.

```
> hay developers que entienden su codigo
> porque usan sus propias practicas
> y escriben codigo sostenible
```

---

## el problema

La IA escribe bonito. Muy bonito. Demasiado bonito. Usa los mismos patrones siempre, las mismas convenciones genericas, el mismo "estilo IA" que todos reconocemos al instante. Y cuando trabajas en un proyecto que ya tiene 10 mil lineas escritas por ti, ese codigo nuevo destaca como dedo en la llaga.

No es mal codigo. Simplemente no es **tu** codigo.

## la solucion

En vez de andar explicando cada vez "pon las llaves asi, los imports aca, las funciones alla", armas tu perfil una vez y la IA lo carga solo.

10 preguntas. Una atras de otra. Escoges entre opciones con codigo de verdad para que se vea exactamente de que estamos hablando. La skill infiere el resto segun tu nivel y lo que ya respondiste. Y genera un STYLE.md que la IA consulta cada vez que escribe.

---

## instalar

### con skills.sh

```bash
npx skills add yoyiyoniu/self-clone
```

### manual

```bash
git clone https://github.com/yoyiyoniu/self-clone ~/dev/self-clone
```

Y despues dile a tu herramienta donde vive:

| herramienta | comando |
|---|---|
| opencode | `ln -sfn ~/dev/self-clone ~/.agents/skills/self-clone` |
| Claude Code | `ln -sfn ~/dev/self-clone ~/.claude/skills/self-clone` |
| Codex CLI | copia `~/.clonestyle/STYLE.md` a `~/.codex/instructions.md` |

Listo. Abre el chat y escribe:
```
clona mi estilo
```

---

## las preguntas

| | pregunta | para elegir |
|---|---|---|
| 1 | ¿que tan experiencia eres? | estudiante / jr / semi-senior / senior |
| 2 | ¿con que lenguaje y framework le mueves mas? | TS+React / Python / Rust / Go / varios |
| 3 | ¿como nombras las cosas? | camelCase / PascalCase / snake_case |
| 4 | ¿funciones en flecha `() => {}` o `function() {}`? | arrow / function / ambas |
| 5 | ¿las llaves como? | misma linea / nueva linea / sin llaves |
| 6 | ¿los imports ordenados o como sea? | ordenados / simple / como sea |
| 7 | ¿tipos explicitos o que infiera? | explicito / inferido / depende |
| 8 | ¿cuando truena algo, como le haces? | try/catch / que truene / logger |
| 9 | ¿comentarios seguido, solo clave, o casi nada? | solo clave / JSDoc / casi nada |
| 10 | ¿tienes alguna mania personal? | (abierta) |

Todas son con botones para elegir y ejemplos de codigo para que no haya duda de lo que estas escogiendo.

---

## que genera

**`.clonestyle/STYLE.md`** — tu perfil de estilo. Con ejemplos de codigo reales, no descripciones genericas. Lo puedes dejar en el proyecto o en tu config global.

**subagente** (solo opencode) — se crea solo en `~/.config/opencode/agent/self-clone.md`. La proxima vez que escribas codigo, lo carga automaticamente.

Si usas Claude Code, puedes copiar el contenido del perfil a tu `CLAUDE.md`. Si usas Codex, a `~/.codex/instructions.md` o al `AGENTS.md` del proyecto.

---

## el espiritu de todo esto

El codigo que escribes tiene tu firma. La forma en que nombras las variables, donde pones las llaves, como manejas los errores, si dejas comentarios o no — todo eso es parte de como piensas. La IA no deberia borrar eso. Deberia adoptarlo.

self-clone no es para escribir codigo "perfecto". Es para escribir codigo que se sienta tuyo. Porque al final del dia, el codigo sostenible no es el que sigue las mejores practicas del universo — es el que entiende el que lo va a mantener. Y ese eres tu.
