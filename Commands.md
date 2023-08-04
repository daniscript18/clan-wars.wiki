## `/createworld`
* Admin: **Líder**
* Alias: `"crearmundo"`
* Uso: `/createworld`
* Descripción: Crea un nuevo mundo en el servidor
* Extra: No pide confirmación

## `/deleteworld`
* Admin: **Líder**
* Alias: `"borrarmundo"`
* Uso: `/deleteworld [worldId]`
  * `worldId`: La ID del mundo, puedes verla en la base de datos o en la lista de mundos
* Descripción: Elimina un mundo del servidor especificando su Id
* Extra: Sacará a todos los que estén dentro del mundo

## `/world`
* Admin: **Líder**
* Alias: `"mundo", "worldconfig", "mundoconfiguracion", "mundoconfiguración"`
* Uso: `/world (worldId)`
  * `worldId`: La ID del mundo, puedes verla en la base de datos o en la lista de mundos
* Descripción: Abre la configuración del mundo
* Extra: Si no se especifica la Id del mundo se abrirá la configuración del mundo donde está el admin

## `/setadmin`
* Admin: **Líder**
* Alias: `"daradmin"`
* Uso: `/setadmin [playerid/name] [adminLevel (0 - 4)]`
  * `playerid`: Id del jugador conectado
  * `name`: Nombre del jugador conectado
  * `adminLevel`: Nivel administrativo a dar _(mínimo 0 y máximo 4)_
* Descripción: Asciende o degrada el nivel administrativo de un jugador conectado
* Extra: Si eres admin rcon entonces podrás usarlo así tu nivel administrativo sea 0

## `/setadmindb`
* Admin: **Líder**
* Alias: `"setadmindatabase", "daradmindb", "daradminbasededatos"`
* Uso: `/setadmindb[id/name] [adminLevel (0 - 4)]`
  * `id`: Id jugador en la base de datos
  * `name`: Nombre del jugador desconectado
  * `adminLevel`: Nivel administrativo a dar _(mínimo 0 y máximo 4)_
* Descripción: Asciende o degrada el nivel administrativo de un jugador desconectado
* Extra: Si eres admin rcon entonces podrás usarlo así tu nivel administrativo sea 0
* Extra: El comando también se puede usar si el jugador está conectado