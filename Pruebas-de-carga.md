Vamos a realizar una prueba de carga sobre nuestra aplicación en heroku, para lo cual vamos a configurar las herramientas y a cargar la información necesaria para lo mismo.

## 1. Carga de información en la base de datos.

Usted debe cargar 1000 registros en la base de datos, conectándose a través de pgadmin a la base de datos creada y realizando la inserción respectiva de los datos.

## 2. Una vez realizada la labor anterior, usted debe realizar la instalación en su equipo, de [Java](https://www.java.com/es/download/) y [Jmeter](https://jmeter.apache.org/download_jmeter.cgi).

El resultado de este paso, será poder ver la interfaz de jmeter de la siguiente manera:
![modelo](https://github.com/soybackend/djangoheroku/blob/master/paso8/1.png)

Ahora vamos a configurar jmeter para realizar una prueba de carga siguiendo estos pasos:

* Agregamos un grupo de usuarios, indicando cuantos serán, cada cuanto se dispararán y el tiempo que durará la prueba.
![modelo](https://github.com/soybackend/djangoheroku/blob/master/paso8/2.png)

![modelo](https://github.com/soybackend/djangoheroku/blob/master/paso8/3.png)

* Ahora, configuramos la petición que realizaremos, indicando el dominio de nuestra aplicación SIN http, el metodo será GET y el path será /, como se muestra en la imagen

![modelo](https://github.com/soybackend/djangoheroku/blob/master/paso8/4.png)

![modelo](https://github.com/soybackend/djangoheroku/blob/master/paso8/5.png)

* Luego vamos a adicionar un listener para poder ver los resultados de la prueba
![modelo](https://github.com/soybackend/djangoheroku/blob/master/paso8/6.png)

![modelo](https://github.com/soybackend/djangoheroku/blob/master/paso8/7.png)

Finalmente ejecutamos la prueba, dando click en el botón verde de play,  si deseamos guardamos el test plan y resultado de ejecutar la misma debe ser:

![modelo](https://github.com/soybackend/djangoheroku/blob/master/paso8/8.png)

## Ahora nos dirigimos a new relic, esperamos unos instantes y analizamos el comportamiento de la aplicación.
