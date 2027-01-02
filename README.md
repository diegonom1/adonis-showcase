<p align="center">
  <img src="media/portada.jpg" alt="Adonis. Entrena. Come. Descansa. Mejor, todo en una." width="100%">
</p>

<h1 align="center">Adonis</h1>

<p align="center">
  <b>Entrena. Come. Descansa.</b><br>
  App móvil que junta entrenamiento, alimentación y sueño en un solo lugar, con rangos, rachas y logros que motivan a ser constante.
</p>

<p align="center">
  <img alt="Flutter" src="https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white">
  <img alt="Dart" src="https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white">
  <img alt="Android" src="https://img.shields.io/badge/Android-34A853?logo=android&logoColor=white">
  <img alt="Proyecto de titulación" src="https://img.shields.io/badge/CETI-Proyecto%20de%20titulaci%C3%B3n-F0834F">
</p>

<table align="center">
  <tr>
    <td align="center"><b>3 pilares</b><br><sub>en una sola app</sub></td>
    <td align="center"><b>43 ejercicios</b><br><sub>con animación de la técnica</sub></td>
    <td align="center"><b>200 alimentos</b><br><sub>en 10 categorías</sub></td>
    <td align="center"><b>21 logros</b><br><sub>y rangos por músculo</sub></td>
    <td align="center"><b>Sin conexión</b><br><sub>con respaldo en la nube</sub></td>
    <td align="center"><b>+1,100 pruebas</b><br><sub>automatizadas</sub></td>
  </tr>
</table>

| | |
|---|---|
| **Mi parte** | Proyecto de titulación en equipo de 2. Me encargué de alimentación, sueño y cuentas con respaldo en la nube ([ver equipo](#equipo)). |
| **Resultado** | Presentado y aprobado en noviembre de 2026; participó en la Expo INGETEC 2026B. |
| **Cómo** | Cada función empezó en un documento de diseño y después se implementó con asistencia de IA ([ver proceso](docs/proceso.md)). |

> [!NOTE]
> Este repositorio es solo de presentación. El código de Adonis es privado; aquí están el video, las capturas, cómo funciona y cómo se hizo.

## Contenido

[Video](#video) · [Qué resuelve](#qué-resuelve) · [Funciones](#funciones) · [Capturas](#capturas) · [Cómo funciona por dentro](#cómo-funciona-por-dentro) · [Diseño](#diseño) · [Cómo se hizo](#cómo-se-hizo) · [Equipo](#equipo) · [Tecnologías](#tecnologías)

## Video

https://github.com/user-attachments/assets/bf38285e-a81c-4d15-8e54-2b0b6391d47a

<p align="center"><sub>Si el video no carga, <a href="https://imgur.com/1C8xFZL">míralo en Imgur</a></sub></p>

## Qué resuelve

Quien entrena por su cuenta suele usar una app para el gimnasio, otra para contar calorías y otra para el sueño. Los datos quedan dispersos y es difícil ver cómo se relacionan entre sí.

Adonis junta los tres pilares en una sola app, con un inicio que resume el día y un sistema de rangos, rachas y logros que motiva a ser constante. Funciona sin conexión y respalda los datos en la nube para no perderlos al cambiar de celular.

<p align="center">
  <img src="media/pantallas.webp" alt="Las cuatro pestañas de Adonis: Inicio, Entrenamiento, Alimentación y Sueño" width="100%">
</p>

## Funciones

### Inicio
- **Hoy toca:** la rutina del día según tu split semanal, o "hoy descansas".
- **Tu día:** calorías y macros contra tu meta, y cómo dormiste anoche.
- **Rachas** de ejercicio, alimentación y sueño, con la semana a la vista.
- **Mapa muscular** con el rango de cada grupo y gráficas de la semana que tú eliges.

### Entrenamiento
- **Rutinas propias y de ejemplo** (Push, Pull y Legs), y un **split semanal** que marca qué toca cada día.
- **Catálogo de 43 ejercicios** con animación de la técnica y filtros por músculo y equipo.
- **Entrenamiento en vivo:** series con peso, repeticiones y descanso (los ejercicios de peso corporal solo piden repeticiones), cronómetro de descanso y resumen al terminar.
- **Historial editable**, 1RM estimado por ejercicio y conversión entre kg y lb.

### Alimentación
- **Meta calórica personal** calculada con la fórmula de Mifflin-St Jeor, con objetivos de proteína, carbohidratos y grasa.
- **Registro por comida** (desayuno, comida, cena y snack) desde un **catálogo de 200 alimentos** en 10 categorías.
- **Crear alimentos y platillos:** las calorías salen de los macros y los platillos se arman con ingredientes, peso cocinado y porciones.
- **Historial por día** que marca cuándo cumpliste la meta.

### Sueño
- **Iniciar sueño y "Ya me levanté"** para registrar cada noche, o registrarla a mano.
- **Alarmas reales del sistema** que se repiten por día de la semana y se pueden posponer o detener.
- **Calidad del sueño en porcentaje**, según la regularidad de tus horarios y el tiempo en cama.
- **Gráfica semanal** con la franja recomendada de 7 a 9 h, horario objetivo y detalle de cada noche.

### Rangos, rachas y logros
- **Rangos en 12 grupos musculares**, de Bronce a Élite, calculados con el 1RM estimado contra estándares de fuerza públicos según sexo y peso corporal. Se ven sobre una figura anatómica en pedestal y no bajan aunque cambie tu peso corporal o entrenes menos.
- **Rachas por pilar** y **21 logros**. Los de racha llevan nombres de la Grecia antigua: Corona de olivo, Corona de laurel y Olimpiada.

### Estadísticas, cuenta y estilo
- **Estadísticas** por semana o periodo: consistencia general y gráficas de cada pilar.
- **Cuenta** con correo verificado o Google, cuestionario inicial de siete pasos, respaldo en la nube e importar y exportar datos.
- **Dos estilos visuales** (Ática y Olimpia), cada uno en tema claro y oscuro.

## Capturas

### Inicio y estadísticas

<table>
  <tr>
    <td align="center"><img src="capturas/inicio.webp" width="190" alt="Inicio con Hoy toca, Tu día y rachas"><br><sub>Inicio</sub></td>
    <td align="center"><img src="capturas/inicio-mapa-muscular.webp" width="190" alt="Mapa muscular y gráficas de la semana"><br><sub>Mapa muscular</sub></td>
    <td align="center"><img src="capturas/inicio-graficas.webp" width="190" alt="Gráficas de calidad de sueño y calorías contra la meta"><br><sub>Gráficas de la semana</sub></td>
    <td align="center"><img src="capturas/estadisticas-general.webp" width="190" alt="Consistencia de cada pilar"><br><sub>Consistencia por pilar</sub></td>
  </tr>
</table>

### Entrenamiento

<table>
  <tr>
    <td align="center"><img src="capturas/entrenamiento.webp" width="190" alt="Pestaña de entrenamiento con split semanal y racha"><br><sub>Split semanal y racha</sub></td>
    <td align="center"><img src="capturas/ejercicios.webp" width="190" alt="Catálogo de ejercicios con filtros"><br><sub>Catálogo de ejercicios</sub></td>
    <td align="center"><img src="capturas/rutina-editor.webp" width="190" alt="Editor de rutina con series, peso, repeticiones y descanso"><br><sub>Editor de rutina</sub></td>
    <td align="center"><img src="capturas/entrenamiento-historial.webp" width="190" alt="Historial de entrenamientos"><br><sub>Historial</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="capturas/rangos.webp" width="190" alt="Rangos sobre la figura anatómica en pedestal"><br><sub>Rangos por músculo</sub></td>
    <td align="center"><img src="capturas/rango-detalle.webp" width="190" alt="Detalle del rango de pectorales con el 1RM estimado"><br><sub>Cuánto falta para subir</sub></td>
    <td align="center"><img src="capturas/estadisticas-entrenamiento.webp" width="190" alt="Entrenamientos y volumen por día"><br><sub>Volumen por día</sub></td>
    <td align="center"><img src="capturas/estadisticas-1rm.webp" width="190" alt="Mejor 1RM estimado y series por grupo muscular"><br><sub>1RM y series por músculo</sub></td>
  </tr>
</table>

### Alimentación

<table>
  <tr>
    <td align="center"><img src="capturas/alimentacion.webp" width="190" alt="Calorías, macros y comidas del día"><br><sub>Tu día en calorías</sub></td>
    <td align="center"><img src="capturas/alimentos-catalogo.webp" width="190" alt="Catálogo de alimentos por categoría"><br><sub>Catálogo de alimentos</sub></td>
    <td align="center"><img src="capturas/agregar-alimento.webp" width="190" alt="Agregar un alimento en gramos"><br><sub>Agregar en gramos</sub></td>
    <td align="center"><img src="capturas/crear-platillo.webp" width="190" alt="Crear un platillo con ingredientes"><br><sub>Crear platillo</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="capturas/platillo-calculos.webp" width="190" alt="Calorías y macros del platillo por porción"><br><sub>Cálculo por porción</sub></td>
    <td align="center"><img src="capturas/alimentacion-historial.webp" width="190" alt="Historial de calorías por día contra la meta"><br><sub>Historial contra la meta</sub></td>
    <td align="center"><img src="capturas/estadisticas-alimentacion.webp" width="190" alt="Estadísticas de alimentación"><br><sub>Estadísticas</sub></td>
    <td></td>
  </tr>
</table>

### Sueño

<table>
  <tr>
    <td align="center"><img src="capturas/sueno.webp" width="190" alt="La noche anterior y la gráfica semanal"><br><sub>Tu noche y la semana</sub></td>
    <td align="center"><img src="capturas/sueno-noches.webp" width="190" alt="Racha y noches recientes con su calidad"><br><sub>Noches recientes</sub></td>
    <td align="center"><img src="capturas/noche-detalle.webp" width="190" alt="Detalle de una noche"><br><sub>Detalle de la noche</sub></td>
    <td align="center"><img src="capturas/alarma-sonando.webp" width="190" alt="Alarma sonando con posponer y detener"><br><sub>Alarma</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="capturas/horario-objetivo.webp" width="190" alt="Horario objetivo de dormir y despertar"><br><sub>Horario objetivo</sub></td>
    <td align="center"><img src="capturas/estadisticas-sueno.webp" width="190" alt="Estadísticas de sueño"><br><sub>Estadísticas</sub></td>
    <td align="center"><img src="capturas/estadisticas-sueno-horarios.webp" width="190" alt="Horas de acostarse y de levantarse"><br><sub>Horarios de la semana</sub></td>
    <td></td>
  </tr>
</table>

## Cómo funciona por dentro

```mermaid
flowchart TB
    subgraph App["App en Flutter"]
        UI["Presentación<br/>pantallas y widgets"] --> Cubit["Cubits<br/>(flutter_bloc)"]
        Cubit --> Dom["Dominio<br/>entidades y reglas"]
        Cubit --> Repo["Repositorios"]
    end
    Repo --> SQLite[("SQLite en el celular<br/>(sqflite)")]
    Seed["Catálogos incluidos en la app<br/>43 ejercicios · 200 alimentos"] --> SQLite
    Repo --> Supa["Supabase<br/>cuentas y respaldo"]
    Google["Inicio de sesión<br/>con Google"] --> Supa
    Alarm["Alarmas del sistema"] --- Cubit
```

Decisiones de arquitectura que guían todo el proyecto:

- **Feature-first en tres capas.** La app se divide en 16 módulos (como entrenamiento, rutinas, alimentación, sueño, estadísticas, gamificación y cuenta), cada uno con dominio, datos y presentación. Los estados de los Cubits son clases selladas y las dependencias se arman en un solo punto de composición.
- **Plan separado de ejecución.** Lo que se registra guarda una copia de los datos: una comida registrada no cambia si después editas el alimento, y un entrenamiento conserva su nombre aunque borres la rutina.
- **Primero sin conexión.** Los datos viven en SQLite en el celular, los catálogos vienen dentro de la app y las fuentes van empaquetadas. La nube solo respalda.
- **Pilares independientes.** Entrenamiento, alimentación y sueño guardan sus datos por separado; solo el Inicio lee de los tres.
- **Cronómetros con marcas de tiempo.** El descanso guarda la hora en que termina, no un contador, así que sigue bien aunque la app pase a segundo plano.

Las fórmulas y sus fuentes (1RM, rangos, calidad del sueño, metabolismo y calorías) están en [docs/referencias.md](docs/referencias.md).

## Diseño

- **Identidad griega:** el nombre, el logo φ (el número áureo), la greca, la figura en pedestal y los logros de coronas vienen de la Grecia antigua, como detalles sobre una interfaz limpia y fácil de usar.
- **Rediseño completo de UX/UI** con un sistema de diseño propio: tokens de color y espacio, componentes comunes y dos estilos (Ática y Olimpia), cada uno en claro y oscuro.
- **Tipografía** Jost en títulos y DM Sans en texto, empaquetadas para funcionar sin internet.
- **Accesibilidad:** pruebas automatizadas de contraste en las cuatro paletas (4.5:1 para texto y 3:1 para figuras) y de textos cortados con letra al 130 % en pantallas, hojas y diálogos.

## Cómo se hizo

- **Scrum** con sprints de una semana y backlog en Notion.
- **Diseño antes que código.** Cada función se diseñó primero en un documento de diseño (tablas y relaciones, funciones, reglas de negocio y validaciones, como no aceptar cantidades de 0 gramos), que refinábamos y después implementábamos con asistencia de IA. El proceso está en [docs/proceso.md](docs/proceso.md).
- **Git** con una rama por función, commits en español y revisión del compañero cuando un cambio tocaba su parte.
- **Calidad:** más de 1,100 pruebas automatizadas con `flutter test`, que pasan todas, además de plan de pruebas, Reporte Técnico, manual técnico y manual de usuario.
- Ninguno de los dos había programado en Dart ni en Flutter antes de este proyecto.

## Equipo

Proyecto de titulación del Tecnólogo en Desarrollo de Software, CETI plantel Tonalá. Presentado y aprobado en noviembre de 2026, y participante en la Expo INGETEC 2026B.

| Integrante | Responsable de |
|---|---|
| **Diego Ismael García Camacho** · [@diegonom1](https://github.com/diegonom1) | Alimentación, sueño y cuentas con respaldo en la nube |
| **Alder Daniel Almaraz Flores** | Entrenamiento, catálogo de ejercicios y gamificación |

Con la asesoría técnica y metodológica de profesoras del CETI.

## Tecnologías

| Herramienta | Para qué se usa |
|---|---|
| Flutter y Dart | App multiplataforma, hoy disponible para Android como APK |
| flutter_bloc (Cubit) | Manejo de estado |
| SQLite (sqflite) | Base de datos local sin conexión |
| Supabase | Cuentas con correo verificado y respaldo de datos |
| Google Sign-In | Inicio de sesión con la cuenta del celular |
| alarm | Alarmas reales del sistema |
| shared_preferences | Preferencias como el estilo y la unidad de peso |
| fl_chart | Gráficas de Inicio y Estadísticas |
| Git, GitHub y Notion | Control de versiones y gestión del proyecto |
| VS Code y Android Studio | Desarrollo y emuladores |

## Lo que sigue

- Versión para iOS y publicación en tiendas.
- Catálogo de alimentos en línea y lectura de código de barras.

## Créditos

- Ejercicios: [hasaneyldrm/exercises-dataset](https://github.com/hasaneyldrm/exercises-dataset). Animaciones y miniaturas de Gym Visual, con licencia comprada.
- Datos de alimentos con base en USDA FoodData Central, tablas del INCMNSZ y etiquetas nutrimentales.
- Fuentes Jost y DM Sans, con licencia SIL Open Font License.

<sub>© 2026 Diego Ismael García Camacho y Alder Daniel Almaraz Flores. Las capturas, el video y el diseño se muestran con fines de portafolio; todos los derechos reservados.</sub>
