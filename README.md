# Salud Fácil

Prototipo académico del proyecto ITI-322, Diseño de Experiencias de Usuario.

Permite practicar el registro inicial, la gestión de medicinas, los recordatorios, las citas y los permisos familiares con datos ficticios.

## Abrir el prototipo

1. Descargue el repositorio con **Code > Download ZIP**.
2. Extraiga la carpeta.
3. Abra `index.html` con Edge, Chrome u otro navegador moderno.
4. Elija **Empezar** o **Entrar con datos de ejemplo**.

El HTML incluye los estilos CSS, los iconos SVG y las funciones JavaScript. No necesita instalación ni conexión para recorrer las pantallas. La lectura en voz depende de las voces disponibles en el navegador.

## Recorridos

- Crear un perfil ficticio y ajustar letra y contraste.
- Agregar una medicina, revisar sus datos y guardarla.
- Confirmar una toma, deshacerla y corregir el registro.
- Consultar o agregar una cita de ejemplo.
- Autorizar o retirar los permisos familiares simulados.
- Consultar un resumen con un permiso profesional independiente.

## Alcance

Se trata de una demostración educativa. Los registros se guardan en este navegador mediante localStorage. Las alarmas en segundo plano, los mensajes, las llamadas y el acceso remoto se representan mediante simulaciones. No existe conexión con servicios de salud. Utilice exclusivamente datos ficticios.

## Evidencias técnicas

`evidencias/resultados-verificacion.json` conserva la verificación del 30 de noviembre de 2026: 34 comprobaciones funcionales aprobadas y veinte estados analizados con axe-core 4.11.0 sin infracciones automáticas detectadas. Estos resultados tienen el alcance descrito en el informe y no constituyen una certificación WCAG ni pruebas con usuarios reales.

El análisis de páginas públicas de competidores no representa una evaluación de sus aplicaciones nativas. CareClinic devolvió una página de bloqueo y fue excluido de la comparación.

## Repetir las comprobaciones

Requiere Node.js, Microsoft Edge, Playwright y conexión para descargar axe y visitar las páginas públicas:

```sh
npm install --no-save playwright
node evidencias/ejecutar-verificacion.cjs
```

El script genera sus resultados en `reejecucion/`. Las páginas externas y sus resultados pueden cambiar con el tiempo.
