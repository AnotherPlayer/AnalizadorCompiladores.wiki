# Analizador Lexico/Sintaxis

Este proyecto fue realizado para la materia de compiladores de la universidad autónoma de campeche, y esta wiki
es parte de la asignación final.

## Partes del Proyecto
- Analizador Lexico usando JFlex
- Analizador de Sintaxis usando JCup
- Editor de Código con sintaxis de código on-the-fly con RSyntaxTextArea

## Operadores  y Simbolos Detectados
- Salto de Linea (\n)
- Tipos de datos byte, int, char, long, float, double, String.
- Comillas ("")
- Palabras Reservadas: if, else, do, while, for.
- Operadores basicos: +-=*/
- Operadores Logicos: &&, ||, !, &, etc.
- Operadores Relacionales: >, <, ==, !=, >=, <<, >>.
- Operadores de Atribucion: +=, -=, *=, /=, %=.
- Operaciones de  Incremento y Decremento: ++, --.
- Booleanos: true, false.
- Parentesis: ().
- Llaves de apertura y cierre: {}
- Corchetes de apertura y cierre: []
- Marcador de inicio del programa: main
- Punto y Coma.

## Ejemplos de uso y funcionamiento
Al iniciar el programa nos aparece esta pantalla donde se muestra el editor de texto, asi como las 2 consolas de resultados y de Logger.
![initWindow](https://i.gyazo.com/e508bf354a2472eb583ff967311c5147.png)

Como se puede observar en la imagen superior, al darle click a "Analizar" el programa analizara la estructura del texto introducido y arrojara
los respectivos resultados en los campos inferiores, el analisis completo en el campo de resultado y de ocurrir algun error (como en la siguiente imagen) en el campo del Logger como se observa a continuacion.
![erroSintaxis](https://i.gyazo.com/964fa7b211176b01b29867de5842cae3.png)

El programa cuenta con carga de archivos como se observa a continuacion.
![fileLoad](https://i.gyazo.com/aeded19cdaf72616b392c079b3f6c0bb.png)
![fileLoad2](https://i.gyazo.com/02deb5498b8bf62792f9a03dc73c0097.png)

Asi como guardado de resultados.
![resultSave](https://i.gyazo.com/9f950203db58ec8c6cf90796c44f3118.png)
**nota del editor**: el error de sintaxis es una previa de la prueba anterior, se tomaron en sucesion por lo cual no se limpio esa caja.

Captura Final del Programa
![finalCap](https://i.gyazo.com/23ef0df5804983f3fa1611621d98e472.png)

## Conclusiones del Proyecto

En este proyecto use Gradle al ser una herramienta que me permite implementar paqueterias y herramientas de manera remota sin tener que agregarlas
manualmente.
Me ha parecido un proyecto interesante sobretodo al uso de JFlex y JCup que son librerias que jamas habia usado, se me ha hecho complejo el usarlas para una persona que las ocupa por primera vez, he tenido ayuda de diversas fuentes tanto como StackOverflow como del propio Profesor.

Aprendi el uso de un editor de sintaxis como lo es [RSyntaxTextArea](https://github.com/bobbylight/RSyntaxTextArea) que es util a la hora de probar
elementos especificos del lenguaje que se uso.

En pocas palabras esta materia me deja en claro que la creacion de un compilador es una tarea muy dificil sobretodo para una sola persona.