El objetivo de este trabajo es crear una aplicación para el control de las estadísticas de un partido de baloncesto tales como puntos, asistencias, rebotes, etc., también se lleva el control de la posesión.

En primer lugar para dar comienzo al partido y con ello modificar las estadísticas se deben introducir los dorsales de los 12 jugadores de cada equipo, cada dorsal será aceptado si está entre 0 y 99 y no ha sido introducido previamente. Aquí se podría haber introducido también el nombre de cada jugador, pero se ha considerado que lo fundamental es el dorsal.

Una vez introducidos los dorsales ya es posible modificar o visualizar las estadísticas de cualquier dorsal, al modificar una estadística esta aumenta su valor en 1. Hay estadísticas que son las que el usuario puede modificar como rebotes, asistencias, faltas o canastas acertadas y otras como valoración, puntos o porcentajes de tiro que cambian en base a otras estadísticas. También informa cuando un jugador debe abandonar el partido tras cometer su quinta falta personal(basado en reglas FIBA, si fueran reglas NBA se eliminaría a la sexta).

Al terminar el partido se guardan dos ficheros de texto, uno por cada equipo, donde aparecen los datos de cada dorsal y los puntos totales. Por falta de tiempo no ha sido posible incluir más estadísticas totales.

Paralelamente se ha creado un contador de posesión que decrece desde 24 segundos hasta pararse en 0. La idea original era comunicar el Arduino con el programa en C y controlar el cronómetro desde el propio programa con opciones de START, STOP Y RESET. Desgraciadamente la conexión no ha funcionado bien y esto no se ha podido incluir en la versión final. 

Si bien este código es funcional y sirve para el objetivo pensado es todavía ampliable, por ejemplo, se le podría añadir que controle quienes son los 5 jugadores de los 12 de cada equipo que están en el campo
