<p align="center">
  <img src="https://josefranciscoochoa1102.files.wordpress.com/2012/07/2680367717_7fd8311831.jpg" width="90" />
</p>

<p align="center">
 UNIVERSIDAD TECNICA PARTICULAR DE LOJA
</p>

 **Fecha:** 27/05/2022

 **Aula:** “A”

 **Prof:** Ing. Jorge Afranio López Vargas

 **Tema:** THREAD MODEL VS ACTOR MODEL

## THREAD MODEL

Un hilo es un flujo de ejecución a través del código de proceso, con su propio contador de programa que realiza un seguimiento de qué instrucción ejecutar a continuación, registros del sistema que contienen sus variables de trabajo actuales y una pila que contiene el historial de ejecución. Un hilo también se denomina proceso ligero. Los subprocesos proporcionan una forma de mejorar el rendimiento de las aplicaciones mediante el paralelismo. Los subprocesos representan un enfoque de software para mejorar el rendimiento del sistema operativo al reducir el subproceso de sobrecarga es equivalente a un proceso clásico.

**Tipos de hilos**

* Hilos de nivel de usuario: hilos administrados por el usuario.
* Hilos a nivel de kernel: hilos administrados por el sistema operativo que actúan sobre el kernel.

## ACTOR MODEL

Un actor es considerado como una primitiva unidad fundamental de computación, es “eso” que recibe un mensaje y hace un computo basado en aquel mensaje. Un actor es una idea bastante similar a lo que se hace en programación orientada a objetos: Un objeto recibe un mensaje (llamada de un método) y hace algo dependiendo en que mensaje recibe (que método estamos llamando). La diferencia fundamental es que los actores son completamente independientes uno del otro y nunca compartirán memoria, también es necesario mencionar que un actor puede mantener un estado privado que no puede ser modificado directamente por otro actor. 

Por lo general un sistema de actores está conformado por 3 elementos:

* **Mensajes:** asincrónicos y contienen cualquier tipo de información.
* **Buzón:** lugar en el que se almacenan los mensajes para el Actor, con la información para procesar.
* **Actor:** proceso, que se encarga de realizar una acción según el mensaje que recibe.

Propiedades de un Actor: Un actor es un proceso con dirección, la dirección es como envías un mensaje a otro actor, los actores pueden tener varias direcciones o una única dirección, así mismo puedes asignar una sola dirección a varios actores, de esta forma es posible satisfacer las demandas de tráfico si un actor no es suficiente.
Un actor tiene las siguientes tareas:

* Almacenar Información.
* Recibir mensajes de otros actores.
* Enviar mensajes a otros actores.
* Crear actores hijos.

## DIFERENCIAS ENTRE THREAD MODEL VS ACTOR MODEL
* El modelo de threads está basado en bloqueos y datos compartidos, el modelo Actor proporciona otro modelo que no comparte ningún dato, sino que se basa en el paso de mensajes para realizar la programación concurrente.
* Los threads comparten una memoria, por lo cual cuando hay un proceso de varios hilos todos comparten una misma memoria y si uno falla todo el proceso falla. En cambio, los actores tienen una memoria propia, por lo cual permite continuar con su ejecución así se halla encontrado algún error.
* El sistema de actores está organizado en una jerarquía en forma de árbol.
* El Actor puede realizar la poderosa función de la programación paralela, es un mecanismo de concurrencia basado en el modelo de eventos.
* Los actores pueden considerarse entidades independientes y no están relacionados entre sí. Sin embargo, pueden comunicarse a través de mensajes.
* Un actor encapsula parte de su estado y lógica de aplicación.

### BIBLIOGRAFÍA


How the Actor Model Meets the Needs of Modern, Distributed Systems • Akka Documentation. (s. f.). Actor Model. https://doc.akka.io/docs/akka/current/typed/guide/actors-intro.html

Onsurbe, J. (2021, 9 marzo). ¿Qué son los sistemas de actores? Una breve aproximación. BBVA Next Technologies. https://www.bbvanexttechnologies.com/blogs/que-son-los-sistemas-de-actores-una-breve-aproximacion/

Introducción a Akka para Java con ejemplos. (s. f.). Introducción. https://www.adictosaltrabajo.com/2015/10/26/introduccion-a-akka-para-java-con-ejemplos/

Alonso, J. S. (2015, 26 octubre). Introducción a Akka para Java con ejemplos. Adictos al trabajo. https://www.adictosaltrabajo.com/2015/10/26/introduccion-a-akka-para-java-con-ejemplos/

Introduction to Threads and Multithreading in OS | Studytonight. (s. f.). Introduction. https://www.studytonight.com/operating-system/multithreading
