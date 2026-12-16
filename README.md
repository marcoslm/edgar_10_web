# Edgar Web

Recreación moderna, como aplicación web, del chatbot **Edgar**.

Edgar es un chatbot de conversación con personalidad, escrito originalmente
en BASIC. Este proyecto lo recrea como una app web actual, conservando su
forma de hablar, su humor y su capacidad de aprender, pero con una interfaz
y un código propios de hoy.

## Origen

El proyecto empezó a finales de los años 80 como un pequeño programa en
GWBASIC, muy simple. Con los años se modificó y amplió en dos ocasiones,
hasta llegar a la versión **Edgar Rebirth Edition**, escrita en FreeBASIC,
que es la base de la que parte esta app web.

El salto al web nace de las limitaciones de las versiones anteriores: el
ejecutable de DOS y la versión portada a Windows quedaron pequeñas y con
resolución reducida. Una app web permite una interfaz más cómoda y moderna
sin perder la personalidad del chatbot.

Las versiones originales (DOS y Windows) pueden consultarse en
<https://github.com/marcoslm/Edgar-1.0>.

## Estado actual

El proyecto está en fase de análisis y planificación. Todavía no hay código
de la aplicación.

## Enfoque técnico

- Aplicación web sin dependencias externas: HTML, JavaScript y CSS.
- Funciona sin conexión.
- Interfaz de chat moderna, no una réplica del terminal antiguo.
- El comportamiento y la personalidad se mantienen fieles al original.

## Desarrollo

La aplicación se está creando con asistencia de IA. Se usa DeepSeek Harness
(dsh) como arnés de desarrollo, Strata como motor de inferencia en local y el
modelo Qwen 4 35B A3B con cuantificación UD Q4_K_XL. Todo se ejecuta en local,
en un equipo y una GPU de hace casi siete años.

El proyecto lo supervisa y dirige Marcos, aunque casi todo el código se
genera asistido por IA (vibe coding).