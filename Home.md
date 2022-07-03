Welcome to the twE100_2122-latam wiki!
Este escape room se basa en un detective que aparece en Colombia y tiene que superar distintas pruebas para escapar.
El programa inicia con un menú donde las opciones son iniciar sesión, registrarse o salir.
![image](https://user-images.githubusercontent.com/61050089/177013647-85b86a79-c2fa-4727-bb37-c04a1e6a9274.png)

Tanto el inicio de sesión como el registro, se basa en la lectura y escritura de un fichero llamado usuarios. Este fichero contiene el usuario, el nombre, un apellido y la contraseña de los jugadores que ya se hayan registrado. Los diferentes elementos se separan por espacios y es un fichero txt. 
El desarrollo de estas opciones se hace comparando este fichero con los datos que se introducen en un vector de estructuras. La estructura que declaramos tiene los mismos datos que el fichero, y el vector es de dimensión 10, como máximo numero de usuarios.
![image](https://user-images.githubusercontent.com/61050089/177013318-8da5857d-7791-4866-b7b8-9828d4082af4.png)

La primera opción, registrarse, comienza con la introducción de un nombre de usuario, con un control para comprobar que el nombre elegido no esta ya cogido. Si esto no es así, se introduce el nombre, apellido y contraseña. En el momento que los datos se introducen, se modifica el fichero "usuarios.txt" añadiéndose el nuevo registro.
Vemos aqui como se registraría:
![image](https://user-images.githubusercontent.com/61050089/177013661-8a2f7448-1123-47d3-8c5c-4a1a37eb8b0c.png)
y aqui como se añade al fichero:
![image](https://user-images.githubusercontent.com/61050089/177013705-b4479b8b-9367-4409-80d4-9d10373fc879.png)
Ahora comprobamos el control del nombre de usuario:
![image](https://user-images.githubusercontent.com/61050089/177013727-04102833-910c-4d37-90b8-ec235be20316.png)




El segundo caso es el inicio de sesión, en el cual se introduce el nombre de usuario y la contraseña, y se comprueba su existencia en el fichero con la funcion strcmp implementada en la libreria <string.h>. Notifica tanto si es correcto como si es incorrecto.
![image](https://user-images.githubusercontent.com/61050089/177033858-10cd57c7-a0aa-4544-9c6d-7705de85a247.png)


Y la ultima opción, salir, con un hasta pronto.
![image](https://user-images.githubusercontent.com/61050089/177033934-14db5088-10e9-4bdb-98ac-5d2acbec7402.png)

Una vez superado este menú, comienza el juego como tal. Cuenta con una introducción a la historia que es lo primero que se imprime en pantalla. Después, se da paso a la primera prueba que debe superar el jugador, una serie de operaciones matemáticas. En el caso de acertarlas superará la prueba, pero si introduce los resultados mal el juego se acaba. 

Caso de responder correctamente:
![image](https://user-images.githubusercontent.com/61050089/177034091-5dfb8621-aa66-4cea-8e92-a412b5bf8ecf.png)
Caso de que sea incorrecto:
![image](https://user-images.githubusercontent.com/61050089/177034109-614521e2-64f8-4628-af04-43250c46c74d.png)









