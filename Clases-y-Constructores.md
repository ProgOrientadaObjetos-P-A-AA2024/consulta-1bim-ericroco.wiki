## Clases
Una clase es una plantilla para crear objetos. Los objetos representan datos y comportamientos relacionados. En Python, una clase se define utilizando la palabra clave class. 
### Ejemplo
class Persona:
    #Este es el constructor
    def __init__(self, nombre, edad):
        self.nombre = nombre  # atributo de instancia
        self.edad = edad      # atributo de instancia

    #Método de la clase
    def saludar(self):
        print(f"Hola, mi nombre es {self.nombre} y tengo {self.edad} años.")
En este ejemplo:

Persona es el nombre de la clase.
__init__ es un método especial conocido como constructor.
self es una referencia a la instancia actual de la clase.
nombre y edad son atributos de la clase.
## Constructores
El constructor es un método especial que se llama automáticamente cuando se crea una instancia de una clase. En Python, el constructor se define con el método __init__. Este método puede tomar parámetros para inicializar los atributos de la clase.

El propósito del constructor es inicializar los atributos de la nueva instancia de la clase.
### Ejemplo
#Crear una instancia de la clase Persona
persona1 = Persona("Ana", 30)

#Llamar al método saludar de la instancia persona1
persona1.saludar()
En este ejemplo, cuando hacemos persona1 = Persona("Ana", 30), el constructor __init__ se llama con nombre igual a "Ana" y edad igual a 30. Esto inicializa los atributos nombre y edad de la instancia persona1.
## Atributos
* Atributos de Instancia: Son variables que pertenecen a cada instancia individual de una clase. En el ejemplo anterior, nombre y edad son atributos de instancia.

* Atributos de Clase: Son variables que son compartidas por todas las instancias de una clase. Se definen dentro de la clase, pero fuera de cualquier método.
class Persona:
    especie = "Humano"  # atributo de clase

    def __init__(self, nombre, edad):
        self.nombre = nombre  # atributo de instancia
        self.edad = edad      # atributo de instancia

    def saludar(self):
        print(f"Hola, mi nombre es {self.nombre} y tengo {self.edad} años. Soy un {Persona.especie}.")
Python también soporta la herencia, lo que permite crear una nueva clase que es una modificación de una clase existente. La nueva clase hereda los atributos y métodos de la clase base.