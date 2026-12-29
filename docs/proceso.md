# Cómo trabajamos

[← Volver al README](../README.md)

## Diseño antes que código

Ninguna función se programó sin antes escribir su **documento de diseño**. Lo redactábamos, lo discutíamos y lo refinábamos hasta resolver todas las decisiones abiertas. Después se implementaba con asistencia de IA, siguiendo el documento al pie de la letra.

Cada documento sigue el mismo orden, que también es el orden en que se piensa la función:

1. **Dominio:** las clases con sus atributos y acciones del negocio («completar serie»), sin SQL ni Flutter.
2. **Cubit:** lo que la pantalla puede pedir y los estados, cada uno con los datos que lleva.
3. **UI:** los widgets con lógica propia y lo que reacciona a cambios de estado o al ciclo de vida de la app.
4. **Datos:** los repositorios y las tablas, con sus claves foráneas y qué pasa al borrar.
5. **Reglas:** las invariantes de la función. Es la sección más importante.
6. **Notas:** decisiones de infraestructura.
7. **Cosas futuras:** lo que todavía no se diseña.

Criterios que seguimos:

- **Las reglas se escriben como afirmaciones verificables**, nunca como intenciones. Por ejemplo, «el número de serie se asigna al crear la serie», y no «mantener la numeración ordenada».
- **Toda ambigüedad se marca como decisión abierta** y la resolvemos nosotros antes de implementar.
- **Plan y ejecución van en tablas distintas**, por ejemplo las series de una rutina y las series de un entrenamiento.

## Ejemplo: reglas del entrenamiento en vivo

Así se veían las reglas del documento de diseño original del entrenamiento:

- No se puede iniciar un entrenamiento sin una rutina.
- El número de serie se asigna al crear la serie, según su posición en el entrenamiento, no al completarla.
- Al eliminar una serie, los números posteriores se recorren para no dejar huecos.
- La duración del entrenamiento no se guarda; se calcula con la hora de inicio y la de fin.
- Un ejercicio no puede existir sin al menos una serie: añadir un ejercicio siempre crea su primera serie.
- Si se borra la rutina, el entrenamiento conserva el nombre que copió al empezar.

## Organización

- **Scrum** con sprints de una semana: reunión semanal para revisar lo terminado, actualizar el backlog en Notion y repartir el trabajo.
- **Una rama de Git por función**, commits en español y merge a `main` cuando la función quedaba completa. Si un cambio tocaba la parte del compañero, se pedía su visto bueno antes.
- **Documentación viva:** además de los documentos de diseño, un archivo de arquitectura con el estado real del código que se actualizaba al terminar cada función.

## Cierre

- Pruebas automatizadas con `flutter test`, incluidas pruebas de contraste de los cuatro temas y una revisión de textos cortados en todas las pantallas.
- Pruebas con usuarios usando el APK de producción.
- Plan de pruebas, Reporte Técnico, manual técnico y manual de usuario.
