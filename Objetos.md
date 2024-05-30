## Clases y Objetos
Un objeto es una instancia de una clase. Una clase define una estructura de datos y un conjunto de comportamientos (métodos) que los objetos creados a partir de ella pueden tener. Los objetos en Python combinan datos (atributos) y funcionalidades (métodos).Primero, necesitas definir una clase antes de poder crear objetos de esa clase.
### Ejemplo
class Persona:
    #Constructor: inicializa los atributos del objeto
    def __init__(self, nombre, edad):
        self.nombre = nombre
        self.edad = edad

    #Método: define un comportamiento
    def saludar(self):
        print(f"Hola, mi nombre es {self.nombre} y tengo {self.edad} años.")
## Creacion de objetos
#Crear un objeto de la clase Persona
persona1 = Persona("Ana", 30)
persona2 = Persona("Luis", 25)

#Llamar al método saludar en cada objeto
persona1.saludar()  # Output: Hola, mi nombre es Ana y tengo 30 años.
persona2.saludar()  # Output: Hola, mi nombre es Luis y tengo 25 años.

## Atributos y Metodos
Los atributos son variables que pertenecen a un objeto. Pueden ser de dos tipos:

Atributos de instancia: Son específicos para cada instancia (objeto) de una clase.
Atributos de clase: Son compartidos por todas las instancias de una clase.
Los métodos son funciones definidas dentro de una clase que describen los comportamientos de los objetos. El primer parámetro de cualquier método en una clase es self, que se refiere al objeto que llama al método.
### Ejemplo
class Persona:
    def __init__(self, nombre, edad):
        self.nombre = nombre
        self.edad = edad

    def saludar(self):
        print(f"Hola, mi nombre es {self.nombre} y tengo {self.edad} años.")

    def es_mayor_de_edad(self):
        return self.edad >= 18
## Encapsulamiento
El encapsulamiento es un principio de POO que restringe el acceso directo a los datos de un objeto y puede prevenir la modificación accidental de datos. En Python, puedes hacer que los atributos sean privados añadiendo un guion bajo antes del nombre del atributo.
### Ejemplo
class Persona:
    def __init__(self, nombre, edad):
        self._nombre = nombre  # Atributo protegido
        self._edad = edad      # Atributo protegido

    def saludar(self):
        print(f"Hola, mi nombre es {self._nombre} y tengo {self._edad} años.")

    def es_mayor_de_edad(self):
        return self._edad >= 18
## Herencia
La herencia permite crear una nueva clase que hereda los atributos y métodos de una clase existente. La clase nueva se llama subclase (o clase derivada) y la clase existente se llama superclase (o clase base).
### Ejemplo
class Persona:
    def __init__(self, nombre, edad):
        self.nombre = nombre
        self.edad = edad

    def saludar(self):
        print(f"Hola, mi nombre es {self.nombre} y tengo {self.edad} años.")

class Empleado(Persona):
    def __init__(self, nombre, edad, puesto):
        super().__init__(nombre, edad)  # Llama al constructor de la clase base
        self.puesto = puesto            # Atributo específico de la subclase

    def trabajar(self):
        print(f"{self.nombre} está trabajando como {self.puesto}.")
