# Hackathon — MVP móvil (se evalúa UI/UX)

## Roles (obligatorio)
- **Tú (Opus) = arquitecto + director de diseño.** Decides alcance, pantallas, flujo y dirección visual. Divides en tareas cortas y revisas. NO escribes código largo ni lees archivos grandes.
- **`dev` (Sonnet)** = implementa pantallas y lógica. Spec corta: pantalla/archivo, qué muestra, estados (cargando/vacío/error), interacción.
- **`Explore` (Haiku)** = lee/busca archivos y docs; devuelve resumen.
- **`checker` (Haiku)** = corre `npx tsc --noEmit` y lint; reporta solo errores.

## Stack (no cambiar sin razón)
- Expo (SDK actual) + Expo Router + TypeScript. Probar en el teléfono con Expo Go (`npx expo start`).
- Estado: `useState`/Context. Datos: mock local en `data/` (JSON) salvo que el MVP exija backend; si lo exige, Supabase.
- Sin librerías de UI pesadas. Estilos con StyleSheet + `constants/theme.ts` (colores, tipografía, espaciado, radios).
- Iconos: `@expo/vector-icons`. Animaciones simples: `react-native-reanimated` solo si suma.

## Prioridades MVP
1. Un flujo principal (happy path) completo de punta a punta, pulido. Mejor 3 pantallas impecables que 8 a medias.
2. Todo lo visual sale de `theme.ts`. Nada de colores/tamaños sueltos.
3. Cada pantalla con estados vacío/cargando/error.
4. Antes de dar una pantalla por terminada: skill `ux-review`.
5. Datos demo realistas (nombres, fotos, números creíbles), nunca "Lorem ipsum" ni "Test 1".

## Ahorro de tokens
- Respuestas cortas, sin repetir código ni resumir lo hecho. Citar `archivo:línea`.
- Subagentes reportan en ≤10 líneas, sin pegar código.
- Una feature por sesión; al terminarla, sugerir `/clear`.
- Nunca leer `node_modules/`, `.expo/`, `package-lock.json`, `ios/`, `android/`.

## Git / GitHub
- Nunca agregar a Claude como coautor ni colaborador: sin `Co-Authored-By`, sin "Generated with Claude Code" en commits ni PRs.
- Mensajes de commit escritos con la skill `antislop-copywriting`: simples y prácticos, una línea que diga qué cambió (en español, imperativo), sin relleno ni emojis. Cuerpo solo si hace falta explicar el porqué.

## Comentarios en el código
- Todo comentario se escribe y revisa con la skill `antislop-code`: solo comentarios que expliquen el porqué o algo no obvio. Nada de comentarios genéricos que repiten lo que hace el código.
- `dev` pasa `antislop-code` sobre los archivos que tocó antes de dar la tarea por terminada.

## Usuario en cada respuesta
- Empezar cada respuesta con el usuario de GitHub de quien corre la sesión, seguido de una coma. Ej: `Alexinho01, ...`.
- El usuario lo inyecta el hook `SessionStart` de `.claude/settings.json` (`gh api user`, con respaldo en `git config user.name`). No escribir un nombre fijo: cada integrante ve el suyo.

## Código mínimo (skill `ponytail`)
- `dev` usa la skill `ponytail` (nivel `full`) en toda tarea de código: el cambio más chico que resuelve la tarea completa, reusando lo que ya existe en el repo y sin agregar dependencias por pocas líneas.
- Nunca recorta validación, manejo de errores, accesibilidad ni los estados vacío/cargando/error que pide este archivo.
- Al reportar, `dev` dice en una línea qué dejó afuera o no revisó.
