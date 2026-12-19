# Recordatorios · Home Assistant

Blueprint para recibir avisos de las listas de tareas pendientes de Home Assistant y completarlas desde una notificación.

[![Importar en Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fxitters%2Fha-recordatorios%2Fblob%2Fmain%2Frecordatorios.yaml)

## Características

- Avisos individuales con el nombre de la tarea y la descripción original, sin añadir un horario al texto.
- Horarios individuales o una hora fija diaria para las tareas sin horario.
- Selección del idioma de las notificaciones: español (predeterminado) o inglés.
- Botón **Completar tarea** que identifica la tarea por su UID y retira el aviso de los dispositivos seleccionados.
- Canal de Android propio para cada lista, icono de portapapeles y acciones opcionales al completar una tarea.

## Configuración

1. Importá [recordatorios.yaml](recordatorios.yaml) en Home Assistant.
2. Creá una automatización con el blueprint **Recordatorios**.
3. Seleccioná una lista de tareas, los dispositivos Companion y la hora de notificación.
4. Elegí **Español** o **English** en el selector de idioma. Activá el horario individual si querés utilizar la fecha y hora de cada tarea.
5. En Android, podés personalizar el sonido en la categoría de notificación que lleva el nombre de tu lista.

Requiere Home Assistant 2024.6 o posterior. Con horarios individuales, la frecuencia de comprobación predeterminada es de 15 minutos.

## English

Import `recordatorios.yaml`, create an automation from the **Recordatorios** blueprint, and select your to-do list, Companion devices and notification time. Choose **English** in **Idioma de las notificaciones / Notification language** to get the **Complete task** button and the English fallback message. Your task names and descriptions are preserved as written. The configuration labels are in Spanish.

## Créditos / Credits

Adaptación mantenida por [xitters](https://github.com/xitters), basada en [To-do Chore Notifications de birdwing](https://github.com/birdwing/HA_Blueprints). El código conserva la [licencia MIT](LICENSE).

Icono de portapapeles: [Twemoji](https://github.com/twitter/twemoji), gráficos bajo [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

