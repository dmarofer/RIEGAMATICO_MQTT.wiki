Un trabajo o tarea de riego esta dividida en varios ciclos de riego seguidos de un tiempo de pausa hasta completar el numero total de ciclos de la tarea. Esto se ha hecho asi para una mejor absorcion del agua por parte de la tierra.

Por ejemplo si tenemos configurado el trabajo con 2 ciclos de 20 segundos y pausa de 60 segundos el controlador realizara las siguientes acciones: INICIO --> RIEGO(20s) --> PAUSA(60s) --> RIEGO(20s) --> FIN

Cada comando que se envie referente al riego al micro, respondera en el stat de dicho comando ( stat/$topic/$comando ) con una cadena JSON con las variables de informacion del trabajo de riego (configuracion parciales, estado, .....)