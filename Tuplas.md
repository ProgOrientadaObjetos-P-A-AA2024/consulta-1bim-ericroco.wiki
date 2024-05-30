Una tupla en Python es una colección de elementos que es ordenada e inmutable. A diferencia de las listas, una vez que se crea una tupla, no se puede modificar, agregar ni eliminar elementos. Las tuplas se utilizan para almacenar varios elementos en una sola variable y son especialmente útiles cuando se necesita una colección inmutable de elementos.
## Caracteristicas
* Ordenadas: Los elementos en una tupla tienen un orden definido.
* Inmutables: Una vez creada, los elementos de una tupla no pueden cambiar.
* Permiten duplicados: Las tuplas pueden contener elementos duplicados.
* Diversos tipos de datos: Una tupla puede contener diferentes tipos de datos (enteros, cadenas, listas, etc.).
## Sintaxis
Las tuplas se definen utilizando paréntesis () y los elementos se separan por comas.
#Crear una tupla
mi_tupla = (1, 2, 3, "a", "b", "c")

#Tupla vacía
tupla_vacia = ()

#Tupla de un solo elemento (necesita una coma al final)
tupla_un_elemento = (1,)
Se puede acceder a los elementos de una tupla utilizando el índice, empezando desde 0.
## Operaciones con Tuplas
* Concatenación: Se pueden concatenar dos o más tuplas utilizando el operador +.
tupla1 = (1, 2, 3)
tupla2 = ("a", "b", "c")
tupla_concatenada = tupla1 + tupla2
print(tupla_concatenada)  # Output: (1, 2, 3, 'a', 'b', 'c')
* Repetición: Se puede repetir una tupla utilizando el operador *.
mi_tupla = (1, 2, 3)
tupla_repetida = mi_tupla * 2
print(tupla_repetida)  # Output: (1, 2, 3, 1, 2, 3)
* Desempaquetado: Se pueden desempaquetar los elementos de una tupla en variables individuales.
mi_tupla = (1, 2, 3)
a, b, c = mi_tupla
print(a, b, c)  # Output: 1 2 3
## Metodos 
* count(): Devuelve el número de veces que un valor aparece en la tupla.
* index(): Devuelve el índice de la primera aparición de un valor en la tupla.
### Ejemplo
mi_tupla = (1, 2, 3, 2, 2, 4)
print(mi_tupla.count(2))  # Output: 3
print(mi_tupla.index(2))  # Output: 1