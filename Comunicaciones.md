Este es el listado de comandos que se le pueden enviar al microcontrolador tanto via puerto serie como via MQTT

Via MQTT escucha los comandos en el topic cmnd/$topic/$comando, siendo $topic el nombre del topic que configuremos inicialmente via el comando correspondiente (MQTTTopic), $comando el nombre del comando a enviar y el PAYLOAD los parametros del comando en caso de que sea un comando con parametros.

Los comandos responderan sus mensajes en el topic stat/$topic/$comando

El microcontrolador tambien envia informacion de telemetria periodicamente al topic tele/$topic/INFO1

Para mas informacion de la comunicaciones es recomandable suscribirse al los topics tele/$topic/# y stat/$topic/#

| COMANDO | PAYLOAD | RESPUESTAS | DESCRIPCCION |
| --- | --- | --- | --- |
| WSsid | SSID | Wssid OK | Configurar el SSID de la WIFI |
| WPasswd | Contraseña | Wpasswd OK | Configurar la contraseña para la WIFI |
| MQTTSrv | HOSTNAME/IP | MQTTSrv OK | Configurar la direccion del Broker MQTT |
| MQTTUser | Usuario | MQTTUser OK | Configurar el usuario del Broker MQTT |
| MQTTPasswd | Contraseña | MQTTPasswd OK | Configurar la contraseña del Broker MQTT |
| MQTTTopic | Topic | MQTTTopic OK | Configurar la raiz de los topics MQTT del controlador Azimut |
| SaveCom | NINGUNO | OK/ERROR | Salvar la configuracion de comunicaciones y reconectar |
| Help | NINGUNO | Ayuda | Muestra la ayuda de los comandos de comunicaciones (solo consola serie) |
| PWMBOMBA | NINGUNO | ESTADO_JSON_RIEGOS | Inicia un trabajo de riego (mas info en apartado trabajos) |
| TRIEGO | Tiempo(sg) | ESTADO_JSON_RIEGOS | Configura el tiempo de riego de cada parcial (mas info en apartado trabajos)|
| TPAUSA | Tiempo(sg) | ESTADO_JSON_RIEGOS | Configurar el tiempo de pausa entre parciales (mas info en apartado trabajos) |
| NPARCIALES | numero | ESTADO_JSON_RIEGOS | Numero de parciales del trabajo (mas info en apartado trabajos) |

