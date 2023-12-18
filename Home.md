# Introducción
En esta wiki se ubicará lo necesario para las pruebas del TERCER ejercicio.

Ejercicio desarrollado por : ``Jose Francisco Gómez-Calcerrada Álvarez`` ``Miguel Gómez Gómez-Lobo``

# Enunciado del Ejercicio
*ET.02.00 Problema Segundo Trabajo Teórico*

En este ejercicio, se pide que, en parejas, realicéis el testing correspondiente a cada uno de los tres
problemas propuestos al final de este documento.

Para ello se pide:

1) Escribir, al menos el pseudocódigo correspondiente al método o a los métodos identificados
2) Identificar las variables que se deben tener en cuenta para probar el método de interés.
3) Identificar los valores de pruebas para cada una de las variables anteriores usando las tres
técnicas vistas en teoría, especificando para cada una cual es la que ha sido usada.
4) Calcular el número máximo posible de casos de pruebas que se podrían generar a partir de los
valores de pruebas (combinatoria).
5) Defina un conjunto de casos de pruebas para cumplir con each use (cada valor una vez)
6) Defina conjuntos de pruebas para alcanzar cobertura pairwaise usando el algoritmo explicado
en clase. Se pueden comprobar los resultados con el programa PICT2
7) Para los trozos de código que incluyan decisiones, proponga conjunto de casos de prueba para
alcanzar cobertura de decisiones
8) Para los trozos de código que incluyan decisiones, proponga conjunto de casos de prueba para
alcanzar cobertura MC/DC.
9) Comente los resultados del número de los casos de pruebas conseguidos en los apartados 4, 5 y
6 ¿qué podría decirse de la cobertura alcanzada?

*ET.02.01 Aspectos generales*

En los siguientes problemas (todos de dificultad similar) se trata de desarrollar una aplicación con al
menos tres clases (la que tenga el main y otra que contenga al menos el método o los métodos que se
pretenden probar) y una última que contenga las clases de prueba.
La idea es hacer para el trabajo teórico los apartados que se piden y para las prácticas de laboratorio la
implementación de las pruebas obtenidas (apartados 5 a 8 con jUnit), creando los informes con Maven
más los plugins especificados en el enunciado de las prácticas (Jacoco y Surefire). El Software producido
tiene que subirse a repositorios en GitHub que se llamarán de la siguiente forma: ISO2-2023-GrupoTesting-Pn, donde Grupo será vuestro grupo de trabajo (p.ej., BC01, A02, …) y n será el problema elegido
(1 a 3). Importante: cada pareja crea su propio repositorio. Los tres repositorios se enlazarán en la wiki
del proyecto principal y se les dará acceso a los profesores de prácticas.
Como recomendación en general, en aquellos casos en lo que sea preciso puede considerarse que los
datos vienen encapsulados en las correspondientes clases (para facilitar la testabilidad y la
mantenibilidad) y que se disparan las excepciones correspondientes. Se recomienda que se asuma el
mayor nivel de generalidad posible, y sin caer en complicaciones excesivas, que se cubran la mayor parte
de los aspectos. No obstante, deben presentarse los ejercicios teóricos y de laboratorios por separado
usando los mecanismos correspondientes y además solo una entrega por cada equipo en los datos
casos.

*ET.02.02 Primer Problema*

Se trata de escribir y probar una clase Persona que inicialice objetos con estados válidos. Los
datos que se deben tomar de la Persona deben ser nombre, apellidos, fecha de nacimiento,
nacionalidad, titulación, certificación de inglés, número de teléfono, y correo electrónico.
Además, teniendo en cuenta la semántica del problema nos interesa incluir métodos que nos
ayuden a determinar si la persona es mayor de edad, si es Europea o no y si puede matricularse
en un programa de doctorado porque tenga una titulación igual o superior a un máster. Valore
en la medida de lo posible, la gestión y uso de excepciones, así como la posibilidad de crear un
programa donde se use la clase persona. Tenga en cuenta, además de las consiguientes
consideraciones semánticas del problema, los siguientes requisitos para el programa:

• La interfaz de usuario será en línea de comando. Se tienen que desarrollar clases con
métodos específicos para leer de teclado y escribir en pantalla cadenas y números.

• Utilice excepciones en aquellos puntos del programa donde sea necesario controlar el
flujo del programa.

• No acople las clases de dominio con interfaz de usuario (p.ej. no genere salidas por
pantalla en las clases de la lógica de dominio)
