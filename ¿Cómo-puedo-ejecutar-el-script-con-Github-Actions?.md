Para ejecutar el script en Github Actions tienes que hacer click en el botón "Use this Template" que aparece en la [página de inicio del repositorio](https://github.com/adrianpaniagualeon/telegram-birthday-reminder-bot).

A continuación tienes que darle un nombre a ese repositorio y elegir la privacidad. Ten en cuenta que Github Actions es gratuito e ilimitado en los repositorios públicos. [Más información](https://github.com/adrianpaniagualeon/telegram-birthday-reminder-bot/wiki/%C2%BFCu%C3%A1l-es-el-precio-de-Github-Actions%3F)

Una vez que se genere el repositorio, dirigete a los ajustes del repositorio y abre la sección "Secrets" donde introduciremos nuestras claves.

Pulsa sobre "New repository secret" y añade los datos uno a uno de la siguiente manera:

|Name|Value|¿Cómo obtenerla?|
|-|-|-|
|CIDTELEGAM|Tu Chat ID de Telegram|[Más Información](https://github.com/adrianpaniagualeon/telegram-birthday-reminder-bot/wiki/%C2%BFC%C3%B3mo-obtener-mi-Chat-ID%3F)
|IDCALENDAR|El ID del Calendario|[Más Información](https://github.com/adrianpaniagualeon/telegram-birthday-reminder-bot/wiki/%C2%BFCu%C3%A1l-es-la-ID-de-mi-calendario%3F)
|KEYCALENDAR|La Clave API de Google Calendar|[Más Información](https://github.com/adrianpaniagualeon/telegram-birthday-reminder-bot/wiki/%C2%BFC%C3%B3mo-crear-una-API-de-Google-Calendar%3F)
|TOKENTELEGAM|El Token del Bot de Telegram|[Más Información](https://github.com/adrianpaniagualeon/telegram-birthday-reminder-bot/wiki/%C2%BFC%C3%B3mo-crear-un-Bot-de-Telegram%3F)

El resultado tiene que quedarte así:

![Github Secrets](https://i.imgur.com/lPV1kOs.jpg)


Después solo tiene que esperar a que sean las 11:00(UTC) para que se ejecute la acción. Puedes cambiar la hora en el archivo `/.github/workflows/action.yaml`