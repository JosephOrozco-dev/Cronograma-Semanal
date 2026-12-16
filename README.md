# Cronograma-Semanal

Aplicación web de página única (index.html) diseñada para gestionar el cronograma semanal, confirmar el cumplimiento diario de actividades con marca de fecha y hora exactas, medir estadísticas semanales, mensuales y anuales, y ajustar horarios mediante instrucciones en lenguaje natural conectadas a la API de Gemini.

Descripción breve (para GitHub / Vercel)

Aplicación web personal de seguimiento de disciplina y cronograma semanal. Permite registrar confirmaciones con fecha y hora exactas, llevar control mensual de horas de predicación con balance diario (superávit/déficit), visualizar estadísticas semanales, mensuales y anuales, y modificar horarios en vivo mediante Gemini API.

Características principales

1. Confirmación de Actividades y Bitácora

Cronograma estructurado (7:00 a. m. – 10:30 p. m.): Organizado de lunes a domingo con vista diaria o semanal completa.

Clasificación por prioridad:

Alta · Espiritual: Oración y lectura de la Biblia, estudio personal, predicación, exhibidor, preparación de reuniones, reuniones y lectura o videos de jw.org.

Media-Alta · Desarrollo: Bloques de estudio y práctica de Desarrollo de software e Inglés.

Libre · Descanso: Pausas entre bloques, descanso, tiempo libre y domingo tarde/noche libre.

Registro con marca temporal: Cada confirmación guarda la fecha y hora exactas en el almacenamiento local (localStorage) junto con una nota opcional.

Gestión manual: Permite añadir nuevas actividades, editar horarios o duraciones, eliminar bloques y restaurar el horario base.

2. Estadísticas y Módulo de Predicación

Métricas por horizonte temporal: Cálculo automático de porcentaje de cumplimiento y tiempo confirmado por Semana, Mes y Año.

Resumen por disciplinas: Seguimiento específico de horas realizadas frente a horas previstas para Desarrollo de software, Estudio de inglés y Vida espiritual.

Control mensual de predicación:

Registro dedicado en horas y minutos tanto al confirmar un bloque de predicación como mediante el botón rápido superior.

Gráfico mensual comparativo (horas realizadas vs. horas programadas por día de la semana).

Balance diario: Cálculo automático de superávit o déficit por día frente a la meta establecida en el cronograma.

3. Asistente IA (Gemini API)

Conexión directa desde el navegador: Permite ingresar una clave de API de Gemini (gemini-2.5-flash o gemini-2.0-flash) almacenada únicamente de forma local.

Edición en vivo del cronograma: Interpreta instrucciones en español para añadir, modificar o eliminar bloques horarios y actualiza inmediatamente la base de datos y las estadísticas.

4. Respaldo y Portabilidad

Exportación e importación JSON: Permite descargar una copia de seguridad completa de actividades y registros para trasladarlos entre dispositivos o restaurarlos cuando sea necesario.

Estructura del proyecto

├── index.html      # Aplicación completa (HTML, Tailwind CSS vía CDN y JavaScript)
└── README.md       # Documentación y descripción del proyecto


No requiere dependencias de compilación, servidores backend ni bases de datos externas para ejecutarse.

Despliegue rápido

Sube index.html y README.md a un repositorio en GitHub.

En el repositorio, abre Settings > Pages.

Selecciona la rama principal (main) y la carpeta raíz (/ (root)), y guarda los cambios.

Accede desde cualquier navegador en PC o dispositivo móvil a través del enlace HTTPS generado.

Privacidad y almacenamiento de datos

Todos los registros de cumplimiento, horas de predicación y ajustes de horario se almacenan localmente en el navegador del usuario mediante localStorage.

La clave de la API de Gemini se guarda exclusivamente en el navegador donde se configura y no se incluye en el código fuente.
