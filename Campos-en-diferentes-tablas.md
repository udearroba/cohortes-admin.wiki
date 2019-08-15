## REUNIÓN

**Uuid**
Identificador de la reunión que se desea agregar.

_Ejemplo:_ 704513307

**Id sistema externo**  
Identificador externo de la reunión que se desea agregar. 

_Formato:_  
&nbsp;&nbsp;&nbsp;Se puede agregar con los guiones generados desde zoom, el proceso de eliminación de  estos guiones se realiza automáticamente.  
_Restricciones:_  
&nbsp;&nbsp;&nbsp;El identificador debe tener como máximo 100 caracteres de longitud.  
_Ejemplos:_  
&nbsp;&nbsp;&nbsp;_1._ 704513307  
&nbsp;&nbsp;&nbsp;_2._ 704-513-307

**URL join**  
Dirección url de la reunión.

_Restricciones:_  
&nbsp;&nbsp;&nbsp;url no debe sobrepasar los 512 caracteres de longitud.  
_Ejemplo:_ `https://udearroba.zoom.us/j/704513307`

URL start
Dirección url de la reunión.

_Restricciones:_
&nbsp;&nbsp;&nbsp;La url no debe sobrepasar los 512 caracteres de longitud.
Ejemplo: https://udearroba.zoom.us/j/704513307


Host id
Correo institucional de quién se encuentra a cargo de la reunión.

Ejemplo: manuel.benjumea@udea.edu.co

Fecha de creación
Fecha de creación de la reunión. (Por defecto se carga la fecha actual)

Formato:  
dd MMM aaaa hh:mm am|pm
Ejemplos:
1) 14 Ago 2019 2:45 PM
2) 24 dic 2010 3:00 am

Nombre
Nombre de la reunión.

Restricciones:
El nombre no debe sobrepasar los 128 caracteres de longitud.
Ejemplo: 
    Informática I 
 

————    OCURRENCIA       

Id sistema externo
Identificador externo de la reunión a la que se desea agregar la ocurrencia. 

Formato: 
Se puede agregar con los guiones generados desde zoom, el proceso de eliminación de  estos guiones se realiza automáticamente.
Restricciones:
El identificador debe tener como máximo 100 caracteres de longitud.
Ejemplos:
1) 704513307
2) 704-513-307


Fecha de inicio
Fecha de inicio de la sesión para la ocurrencia.

Formato:  
dd MMM aaaa hh:mm am|pm
Ejemplo:
14 Ago 2019 2:45 PM

Duración
Duración temporal que tuvo la ocurrencia.

Formato:  
hh:mm:ss
Ejemplo:
1:13:56

Estado
Estado de la ocurrencia. 

Ejemplos:
finalizado
FINALIZADO


————    GRABACIÓN

Id sistema externo
Identificador externo de la ocurrencia a la que se desea agregar la grabación. 
1
Formato: 
Se puede agregar con los guiones generados desde zoom, el proceso de eliminación de  estos guiones se realiza automáticamente. 
Restricciones:
El identificador debe tener como máximo 100 caracteres de longitud.
Ejemplos:
1) 704513307
2) 704-513-307

Play url
Dirección url donde se encuentra contenida la grabación de la ocurrencia. 

Restricciones:
La url no debe sobrepasar los 512 caracteres de longitud.
Ejemplo:
https://udearroba.zoom.us/recording/share/tjQc0JAptq45ooXqpnvopKM0puJwhtyTBVJThBNZwNawIumekTziMw?startTime=1533078055000

Duración
Duración temporal de la grabación.

Formato:  
hh:mm:ss
Ejemplo:
1:13:56

 
————    ARCHIVO
                                                     
Id sistema externo
Identificador externo de la grabación a la que se desea agregar el archivo. 

Formato: 
Se puede agregar con los guiones generados desde zoom, el proceso de eliminación de  estos guiones se realiza automáticamente.
Restricciones:
El identificador debe tener como máximo 100 caracteres de longitud.
Ejemplos:
1) 704513307
2) 704-513-307

Formato
Tipo de formato que tiene el archivo que se va a agregar.

Ejemplos:
1) txt
2) mp4
Url
Dirección url donde se encuentra contenido el archivo que se desea agregar a la grabación.

Restricciones:
La url no debe sobrepasar los 512 caracteres de longitud.
Ejemplo:
https://udearroba.zoom.us/recording/download/Lg2w58FAanWYdvagrEwWpZhi4UC9RBCinZTJ2kj5aU5DSPG6vL-3l9lwEEpL7nxh

Peso
Peso del archivo a agregar, especificado en bytes.

Formato:  
valor  B|kB|MB|GB.
Ejemplos:
1) 10 MB
2) 1 GB
3) 200 B
