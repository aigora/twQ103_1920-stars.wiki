#### **PLATAFORMA VIRTUAL STARS** 
***
#####

![](https://github.com/aigora/twQ103_1920-stars/blob/master/logo.png)
***




***
_**¿ Qué es la plataforma virtual STARS y de qué trata ?**_


STARS es una plataforma virtual que nació con una finalidad educativa . En la que se podrá acceder a varios cursos de interés educativo y profesional para tu formación como estudiante y matricularte en ellos .
En esta plataforma podrás crear tu propia cuenta registrándote en nuestra base de datos ; así mismo se podrá ver la cantidad de cursos disponibles , con el número de horas y los créditos que se pueden obtener.
***

_**Diagrama de flujo**_

Mostramos el diagrama de flujo general del programa que explica su funcionamiento.

![](https://github.com/aigora/twQ103_1920-stars/blob/master/Diagrama-flujo.png)


_**Uso de la plataforma virtual paso a paso**_

A continuación se hará un resumen del funcionamiento de la plataformas y los pasos a seguir 👍 

1. Bienvenida a la plataforma STARS
   En la cual aparece mi menú de opciones . Y puesto que sea la primera vez que se acceda al sitio web , primero se procederá al registro del usuario.

![](https://github.com/aigora/twQ103_1920-stars/blob/master/ejecucion1.png)

2. Se accede al registro del usuario introduciendo los siguientes datos y el programa finalmente dirá que el usuario se ha registrado correctamente , para ello debe el usuario crear un "nombre de usuario" y una "contraseña" para poder acceder a la matricula. Es importante recalcar que se pedira una contraseña de tipo numerica ya que es la forma "más práctica" ,puesto que en nuestra plataforma se pedirá de forma reiterada para acceder a los diversos espacios de STARS.

![](https://github.com/aigora/twQ103_1920-stars/blob/master/ejecucion2.png)

3. Una vez registrado el programa volverá al menú principal y le pedirá que introduzca nuevamente la opción , a lo que el usuario ya podrá a la opción B para acceder a su cuenta e introducir su nombre de usuario y contraseña.

![](https://github.com/aigora/twQ103_1920-stars/blob/master/ejecucion3.png)
![](https://github.com/aigora/twQ103_1920-stars/blob/master/ejecucion4.png)

4. Luego de acceder a la cuenta , se le mostrará por pantalla otro menú de opciones . A continuación se muestra el menú de opciones , con las opciones elegidas en el orden que se recomienda : 
![](https://github.com/aigora/twQ103_1920-stars/blob/master/ejecucion5.png)
* Opción 2: Se muestran los cursos disponibles.
![](https://github.com/aigora/twQ103_1920-stars/blob/master/ejecucion6.png)

Las asignaturas mostradas son leidas por el fichero asignaturas.txt que previamente se abrió.
A continuación mostraremos parte del código:
```````
while (fscanf(fentrada, "%s %f %f", materias[nAsignaturas].materia, &materias[nAsignaturas].ncreditos, &materias[nAsignaturas].nhoras) != EOF) {
printf("%s        %.2f       %.2f\n", materias[nAsignaturas].materia, materias[nAsignaturas].ncreditos, materias[nAsignaturas].nhoras);
nAsignaturas++;		
}
fclose(fentrada);
```````
Aqui se puede observar el fichero asignaturas.txt.
![](https://github.com/aigora/twQ103_1920-stars/blob/master/ejecucion10.PNG)
* Opción 1: Donde se podrá seleccionar los cursos que se quiera cursar y matricularse .
![](https://github.com/aigora/twQ103_1920-stars/blob/master/ejecucion7.png)
* Opción 3 : se muestra un resumen de los datos del usuario con los cursos elegidos .
![](https://github.com/aigora/twQ103_1920-stars/blob/master/ejecucion8.png)
* Opción 4 :sale del programa .
![](https://github.com/aigora/twQ103_1920-stars/blob/master/ejecucion9.png)

