# Python_katas
PROYECTO LÓGICA: Katas de Python

Ejercicio 1: Escribe una función que reciba una cadena de texto como parámetro y devuelva un diccionario con las frecuencias
de cada letra en la cadena. Los espacios no deben ser considerados. Primera dificultad conseguir diferenciar enumerar con la función que utiliza diccionario y cuenta el número de caracteres cuando los enumera al mismo tiempo. 

Ejercicio 2: Dada una lista de números, obtén una nueva lista con el doble de cada valor. Usa la función map() Práctica en clases al cuadrado que usa función en apuntes en visual + el paso de pasarlo a lista con List(map) En este caso mantuve sqr de square como nombre al definir la función pero podríamos usar otras letras

Ejercicio 3: Función que tome una lista de palabras y una palabra objetivo como parámetros. La función debe
devolver una lista con todas las palabras de la lista original que contengan la palabra objetivo. Dificultades comprender que si la lista de origen viene escrita en mayúsculas puede obviarse alguna de las palabras y no retornar con coincidencia con la palabra objetivo establecida asique he indicado la palabra.lower() para evitar este fallo en el resultado. 

Ejercicio 4. Genera una función que calcule la diferencia entre los valores de dos listas. Usa la función map()
Para números es útil pero no para tipo string, cuando una lista tiene más elementos que otra también dará error. 

Ejercicio 5.Ecribe una función que tome una lista de números como parámetro y un valor opcional nota_aprobado, que por
defecto es 5. La función debe calcular la media de los números en la lista y determinar si la media es mayor o igual
que nota aprobado. Si es así, el estado será "aprobado", de lo contrario, será "suspenso". La función debe devolver
una tupla que contenga la media y el estado. Dificultar asegurarse de incluir notas con decimales para el cálculo definiendo el n° de lista como float, list[float] funciona bien en ejecución tanto con enteros ([6, 7]) como con decimales ([6.5, 7.2]). Sino pudieramos usar numeros: list[float | int], nota_aprobado: float | int = 5=
) -> tuple[float, str]:

Ejercicio 6. Escribe una función que calcule el factorial de un número de manera recursiva. Dificultad recordar qué es un factorial y definir que no sea negativo para que tenga un fin. Recursivo es cuenta atrás.
   
Ejercicio 7. Genera una función que convierta una lista de tuplas a una lista de strings. Usa la función map()

8. Escribe un programa que pida al usuario dos números e intente dividirlos. Si el usuario ingresa un valor no numérico
o intenta dividir por cero, maneja esas excepciones de manera adecuada. Asegúrate de mostrar un mensaje
indicando si la división fue exitosa o no.

9. Escribe una función que tome una lista de nombres de mascotas como parámetro y devuelva una nueva lista
excluyendo ciertas mascotas prohibidas en España. La lista de mascotas a excluir es ["Mapache", "Tigre",
"Serpiente Pitón", "Cocodrilo", "Oso"].Usa la función filter()



10. Escribe una función que reciba una lista de números y calcule su promedio. Si la lista está vacía, lanza una
excepción personalizada y maneja el error adecuadamente.


11. Escribe un programa que pida al usuario que introduzca su edad. Si el usuario ingresa un valor no numérico o un
valor fuera del rango esperado (por ejemplo, menor que 0 o mayor que 120), maneja las excepciones
adecuadamente.


12. Genera una función que al recibir una frase devuelva una lista con la longitud de cada palabra. Usa la función map()

13. Genera una función la cual, para un conjunto de caracteres, devuelva una lista de tuplas con cada letra en mayúsculas y minúsculas. Las letras no pueden estar repetidas .Usa la función map()

14. Crea una función que retorne las palabras de una lista de palabras que comience con una letra en especifico. Usa la
función filter()

15.Crea una función lambda que sume 3 a cada número de una lista dada.

16. Escribe una función que tome una cadena de texto y un número entero n como parámetros y devuelva una lista de
todas las palabras que sean más largas que n. Usa la función filter()
