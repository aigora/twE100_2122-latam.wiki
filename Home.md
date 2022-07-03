Welcome to the twE100_2122-latam wiki! 
El logo de nuestro escape room es el siguiente:

![LOGO 2](https://user-images.githubusercontent.com/61050089/177039619-3f2747c7-bfe8-4ff0-acfa-b8395eb3c73c.png)



Este escape room se basa en un detective que aparece en Colombia y tiene que superar distintas pruebas para escapar.
Para comenzar, vamos a ver el diagrama de flujo para tener una visión general del funcionamiento del programa:
![Untitled Diagram drawio (2)](https://user-images.githubusercontent.com/61050089/177037888-63ea1a44-9ea0-4788-87f8-ddc1da63ff14.png)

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

Una vez superado este menú, comienza el juego como tal. La implementación del juego viene dada por una funcion tipo void denominada "latam", que a su vez contiene la llamada a las demás funciones para que el juego transcurra, después del inicio de sesión o registro.
![image](https://user-images.githubusercontent.com/61050089/177047202-f9b11c05-b32d-4d9f-abeb-6e41ffb53a8b.png)

 La introducción a la historia es lo primero que se imprime en pantalla da paso a la primera prueba que debe superar el jugador, una serie de operaciones matemáticas. En el caso de acertarlas superará la prueba, pero si introduce los resultados mal el juego se acaba. 

Caso de responder correctamente:
![image](https://user-images.githubusercontent.com/61050089/177034091-5dfb8621-aa66-4cea-8e92-a412b5bf8ecf.png)
Caso de que sea incorrecto:
![image](https://user-images.githubusercontent.com/61050089/177034109-614521e2-64f8-4628-af04-43250c46c74d.png)



Lo siguiente que se imprime por pantalla es la explicación de la segunda prueba y la misma, un ahorcado. En él, para jugar de manera óptima, debes pedir a alguien que introduzca una palabra, y ser tú el que la adivines. 
![image](https://user-images.githubusercontent.com/61050089/177035132-b991e0fb-59bb-4395-a3f3-86e1cabdb165.png)
Tiene 2 contadores, letras acertadas y oportunidades restantes, que son 4. Si la letra es correcta se imprimirá en el hueco que le corresponda, y si no, las oportunidades disminuirán. Las oportunidades no se modifican si la letra que se introduce es la correcta. 
Evidentemente, si los errores llegan a 4 no se supera el escape room.
![image](https://user-images.githubusercontent.com/61050089/177038120-8bf3c9ea-fd8d-4aff-80f9-683a1812a1e0.png)
![image](https://user-images.githubusercontent.com/61050089/177038136-e2be7e3e-2b78-4149-8b15-cec62cd6600b.png)
![image](https://user-images.githubusercontent.com/61050089/177038140-a6876ecf-f195-40d2-a349-c59e10ad4607.png)




Respecto a la programación del código, cuenta con 3 estructuras, la de jugadores para el inicio de sesión con los datos explicados antes y 2 para el snake.
![image](https://user-images.githubusercontent.com/61050089/177047253-375bc4c6-6ea1-4a1c-83c3-cb1cf98638d8.png)
Después encontramos los prototipos de las funciones utilizadas. 
![image](https://user-images.githubusercontent.com/61050089/177047286-029a2038-3103-4630-8bb9-e8770a6a1a3b.png)

En el snake empiezas con una serpiete de tamaño 4 representada por varias 'x' y una cara. El objetivo es ir comiéndose las frutas (picas) para ir aumentando de tamaño. Para controlar la serpiente se utilizaran las teclas 'w''a''s''d'. 
![Captura de pantalla (66)](https://user-images.githubusercontent.com/101331309/177058036-c45fac0b-c930-4508-aca6-839c5228bdea.png)

(El mapa no sale completo porque se borra y se vuelve a escribir continuamente)

Cada vez que la cabeza de la serpiente toque una fruta el tamaño de la serpiente crecerá en 1.
![Captura de pantalla (67)](https://user-images.githubusercontent.com/101331309/177057991-8bf1a82d-6fdd-45e8-a2ba-7ee8272b71cc.png)

Si la cabeza de la serpiente toca algunos de los laterales del mapa el jugador perderá la partida.
![Captura de pantalla (63)](https://user-images.githubusercontent.com/101331309/177056984-6f7ff212-0ba1-42ca-99d1-87654a0ab72e.png)

También se perderá la partida si la serpiente se muerde a si misma.
![Captura de pantalla (65)](https://user-images.githubusercontent.com/101331309/177057950-4e8443e0-b303-4204-944e-83e9a65e7462.png)

El jugador ganará la partida al llegar a un determinado tamaño.
![Captura de pantalla (68)](https://user-images.githubusercontent.com/101331309/177057007-09b3174f-c025-45b4-8e6a-377f2ae7a37a.png)

El código se basa en dos estructuras, la de la serpiente y la de la fruta. En la de la serpiente almacenaremos la posición de cada una de sus vertebras mediante un vector, tanto en x como en y. También la usaremos para saber hacia que dirección tiene que ir la serpiente con modx y mody; asi como para saber los caracteres que tiene que imprimir el programa.
![Captura de pantalla (69)](https://user-images.githubusercontent.com/101331309/177058339-c210e631-ae84-4c79-93b0-c414e9c3b849.png)

Se definirá posición inicial de la serpiente, su tamaño y dirección usando la función inicio(), así como la de la manzana.
![Captura de pantalla (71)](https://user-images.githubusercontent.com/101331309/177058559-ba901839-9821-43b2-8ddd-dbd920ae6877.png)

El mapa del programa estará definido por una matriz llamada "mapa[v][h]". El mapa se inicializará con la función inputmapa() usando dos for para recorrer la matriz.
![Captura de pantalla (70)](https://user-images.githubusercontent.com/101331309/177058454-2970b329-6d34-4b87-9b37-387d1383010c.png)

La apariencia de la serpiente se definirá usando la función inputdato() dando de los caracteres necesarios y la posición de todas las vertebras de la serpiente a partir de la cabeza.
![Captura de pantalla (72)](https://user-images.githubusercontent.com/101331309/177058993-6171ed83-1a24-48cb-ab5e-01a7e2ac717e.png)

Después daremos paso a la función bucle cuya función es que el programa se ejecute hasta que el jugador pierda o gane. Para que el juego se mueva usamos system("cls") para borrar todo lo que hay en la pantalla y luego reescribimos el mapa mediante printmap().
![Captura de pantalla (73)](https://user-images.githubusercontent.com/101331309/177059028-afb7db12-4543-4a8b-8b33-fd8f91e8c889.png)
![Captura de pantalla (74)](https://user-images.githubusercontent.com/101331309/177059054-391081ab-6ab5-422b-950b-53749e0c9ac1.png)

Mediante la función input() usando varios if leeremos si el jugador a pulsado una tecla, ha comido una fruta, se ha chocado con la pared o contra si mismo. A partir de esto modificaremos su dirección con modx y mody, su tamaño con el puntero *tam y sabremos si ha muerto con *muerte.
![Captura de pantalla (75)](https://user-images.githubusercontent.com/101331309/177059091-e8ce7979-79b6-475c-a1e9-e8a37feaca5c.png)
Esta parte es la que utilizamos para leer el teclado
![Captura de pantalla (76)](https://user-images.githubusercontent.com/101331309/177059113-c561ba94-8ad6-4e06-b5bf-e25d04be6d68.png)

Después en la función reescribir() reutilizaremos la función inputmap() para volver a crear el mapa y usaremos intputdato2() para darle los nuevos valores a los vectores que conforman la serpiente. La posición de las vertebras siempre será la misma posición de la vertebra que iba delante de ella un "turno" antes.
![Captura de pantalla (77)](https://user-images.githubusercontent.com/101331309/177059136-ac51e7f5-712a-4a74-aeeb-4a9113231ac0.png)









