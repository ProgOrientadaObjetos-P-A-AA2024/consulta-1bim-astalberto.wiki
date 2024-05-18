# Clases, Objetos y Constructores
## Clases
Una **clase** es un elemento de la programación orientada a objetos que actúa como una plantilla y va a definir las características y comportamientos de una entidad

Al crear una nueva clase, se crea un nuevo tipo de objeto, permitiendo crear nuevas instancias de ese tipo. Cada instancia de clase puede tener atributos adjuntos para mantener su estado. Las instancias de clase también pueden tener métodos (definidos por su clase) para modificar su estado.

Las clases de Python proveen todas las características normales de la Programación Orientada a Objetos: el mecanismo de la herencia de clases permite múltiples clases base, una clase derivada puede sobre escribir cualquier método de su(s) clase(s) base.

   class numero:

    def __init__(self, numero):
        self.num= numero
    def imprimirNum(self):
        print(self.num)


### def
La palabra clave def () en Python se usa para definir la función que los usuarios pueden usar para crear su propia función.
La definición de la función no ejecuta el cuerpo de la función; esto se ejecuta solo cuando se llama a la función.

### __init__
En Python, __init__ es un método de instancia que inicializa un objeto recién creado. Toma el objeto como primer argumento seguido de argumentos adicionales. El método toma el objeto como su primer argumento (self), seguido de cualquier argumento adicional que deba pasarle.
### Self
Self representa la instancia de la clase. Al usar “self” podemos acceder a los atributos y métodos de la clase en Python.


Bibliografia
https://docs.python.org/es/3/tutorial/classes.html