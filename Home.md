Welcome to the twE100_2122-latam wiki!
Este escape room se basa en un detective que aparece en Colombia y tiene que superar distintas pruebas para escapar.
Para comenzar, vamos a ver el diagrama de flujo para tener una visión general del funcionamiento del programa:
[diagrama de flujo](<mxfile host="app.diagrams.net" modified="2022-07-03T11:35:15.884Z" agent="5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/103.0.0.0 Safari/537.36" etag="jxUpFe7n7EdYgh2OpiM8" version="18.1.3" type="google"><diagram id="AMMhN0Y8M0SnNYIuI8J5" name="Page-1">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</diagram></mxfile>)

El programa inicia con un menú donde las opciones son iniciar sesión, registrarse o salir.
![image](https://user-images.githubusercontent.com/61050089/177013647-85b86a79-c2fa-4727-bb37-c04a1e6a9274.png)

Tanto el inicio de sesión como el registro, se basa en la lectura y escritura de un fichero llamado usuarios. Este fichero contiene el usuario, el nombre, un apellido y la contraseña de los jugadores que ya se hayan registrado. Los diferentes elementos se separan por espacios y es un fichero txt. 
El desarrollo de estas opciones se hace comparando este fichero con los datos que se introducen en un vector de estructuras. La estructura que declaramos tiene los mismos datos que el fichero, y el vector es de dimensión 10, como máximo numero de usuarios.
![image](https://user-images.githubusercontent.com/61050089/177013318-8da5857d-7791-4866-b7b8-9828d4082af4.png)

La primera opción, registrarse, comienza con la introducción de un nombre de usuario, con un control para comprobar que el nombre elegido no esta ya cogido. Si esto no es así, se introduce el nombre, apellido y contraseña. En el momento que los datos se introducen, se modifica el fichero "usuarios.txt" añadiéndose el nuevo registro.  A su vez, se da paso al comienzo del juego.
Vemos aqui como se registraría:
![image](https://user-images.githubusercontent.com/61050089/177013661-8a2f7448-1123-47d3-8c5c-4a1a37eb8b0c.png)
y aqui como se añade al fichero:
![image](https://user-images.githubusercontent.com/61050089/177013705-b4479b8b-9367-4409-80d4-9d10373fc879.png)
Ahora comprobamos el control del nombre de usuario:
![image](https://user-images.githubusercontent.com/61050089/177013727-04102833-910c-4d37-90b8-ec235be20316.png)
Y como da paso al juego una vez realizado el registro:
![image](https://user-images.githubusercontent.com/61050089/177034477-5aa9f213-8052-498c-a2b5-7cfa5fa61af2.png)





El segundo caso es el inicio de sesión, en el cual se introduce el nombre de usuario y la contraseña, y se comprueba su existencia en el fichero con la funcion strcmp implementada en la libreria <string.h>. Notifica tanto si es correcto como si es incorrecto, y si es correcto comienza el juego.
Si es correcto:
![image](https://user-images.githubusercontent.com/61050089/177034402-15c83450-757e-4e9c-9afa-7561e06c7cbb.png)
Si es incorrecto:
![image](https://user-images.githubusercontent.com/61050089/177034432-5cd5c428-9d54-42f0-b1cc-e3662beedd7a.png)





Y la ultima opción, salir, con un hasta pronto.
![image](https://user-images.githubusercontent.com/61050089/177033934-14db5088-10e9-4bdb-98ac-5d2acbec7402.png)

Una vez superado este menú, comienza el juego como tal. La implementación del juego viene dada por una funcion tipo void denominada "juego", que a su vez contiene la llamada a las demás funciones para que el juego transcurra, después del inicio de sesión o registro 
 La introducción a la historia es lo primero que se imprime en pantalla da paso a la primera prueba que debe superar el jugador, una serie de operaciones matemáticas. En el caso de acertarlas superará la prueba, pero si introduce los resultados mal el juego se acaba. 
(falta adjuntar foto de la función juego completa)

Caso de responder correctamente:
![image](https://user-images.githubusercontent.com/61050089/177034091-5dfb8621-aa66-4cea-8e92-a412b5bf8ecf.png)
Caso de que sea incorrecto:
![image](https://user-images.githubusercontent.com/61050089/177034109-614521e2-64f8-4628-af04-43250c46c74d.png)



Lo siguiente que se imprime por pantalla es la explicación de la segunda prueba y la misma, un ahorcado. En él, para jugar de manera óptima, debes pedir a alguien que introduzca una palabra, y ser tú el que la adivines. 
![image](https://user-images.githubusercontent.com/61050089/177035132-b991e0fb-59bb-4395-a3f3-86e1cabdb165.png)
Tiene 2 contadores, letras acertadas y oportunidades restantes, que son 4. Si la letra es correcta se imprimirá en el hueco que le corresponda, y si no, las oportunidades disminuirán. Las oportunidades no se modifican si la letra que se introduce es la correcta. 
Evidentemente, si los errores llegan a 4 no se supera el escape room.









