## Listas
Una lista es una colección ordenada de elementos que pueden ser de diferentes tipos (enteros, cadenas, flotantes, otras listas, etc.). Las listas en Python son dinámicas, lo que significa que pueden cambiar de tamaño (añadir o eliminar elementos) y su contenido puede modificarse.Puedes crear una lista usando corchetes [] o la función list().
### Ejemplo
# Lista vacía
lista_vacia = []

# Lista con elementos
lista = [1, 2, 3, 4, 5]

# Lista con diferentes tipos de datos
lista_mixta = [1, "Hola", 3.14, True]
Los elementos de una lista se acceden usando índices. Los índices en Python comienzan en 0.
lista = [10, 20, 30, 40, 50]

# Acceder al primer elemento
print(lista[0])  # Output: 10

# Acceder al último elemento
print(lista[-1])  # Output: 50
Puedes cambiar el valor de un elemento de la lista asignando un nuevo valor a un índice específico.
## Metodos
* append(): Añade un elemento al final de la lista.
* insert(): Inserta un elemento en una posición específica.
* remove(): Elimina la primera ocurrencia de un elemento.
* pop(): Elimina y devuelve el elemento en una posición específica (por defecto el último).
* clear(): Elimina todos los elementos de la lista.
* index(): Devuelve el índice de la primera ocurrencia de un elemento.
* count(): Devuelve el número de veces que un elemento aparece en la lista.
* sort(): Ordena los elementos de la lista en orden ascendente.
* reverse(): Invierte el orden de los elementos en la lista.
### Ejemplo
lista = [10, 20, 30, 40, 50]

#Añadir un elemento al final
lista.append(60)
print(lista)  # Output: [10, 20, 30, 40, 50, 60]

#Insertar un elemento en una posición específica
lista.insert(2, 25)
print(lista)  # Output: [10, 20, 25, 30, 40, 50, 60]

#Eliminar un elemento
lista.remove(30)
print(lista)  # Output: [10, 20, 25, 40, 50, 60]

#Eliminar y devolver el último elemento
ultimo = lista.pop()
print(ultimo)  # Output: 60
print(lista)  # Output: [10, 20, 25, 40, 50]

#Ordenar la lista
lista.sort()
print(lista)  # Output: [10, 20, 25, 40, 50]

#Invertir el orden de la lista
lista.reverse()
print(lista)  # Output: [50, 40, 25, 20, 10]
## Listas anidadas
Una lista puede contener otras listas, lo que permite crear estructuras de datos más complejas.
### Ejemplo
lista_anidada = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]

#Acceder al primer elemento de la segunda lista
print(lista_anidada[1][0])  # Output: 4
Puedes usar un bucle for para iterar a través de los elementos de una lista.
La comprensión de listas es una manera concisa de crear listas. Se utilizan para aplicar una expresión a cada elemento de una secuencia o iterable.