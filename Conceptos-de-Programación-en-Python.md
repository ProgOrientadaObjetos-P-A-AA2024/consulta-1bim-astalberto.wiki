# Clases, Objetos y Constructores
## Clases
Una *clase* es un elemento de la programación orientada a objetos que actúa como una plantilla y define las características y comportamientos de una entidad. Las clases en Python proporcionan todas las características típicas de la Programación Orientada a Objetos, incluyendo:

Herencia de clases: permite que una clase derive de una o más clases base.
Sobrescritura de métodos: una clase derivada puede sobrescribir cualquier método de su(s) clase(s) base.
Por ejemplo, considere la siguiente clase en Python:
```python
   class numero:

    def __init__(self, numero):
        self.num= numero
    def imprimirNum(self):
        print(self.num)
```
En este ejemplo, Numero es una clase que tiene un atributo num y un método imprimir_num que imprime el valor de num

## Objetos

Un objeto es una instancia única de una clase que representa una entidad con un estado y comportamiento definidos por sus atributos y métodos. Cuando se crea una nueva clase, se define un nuevo tipo de objeto, lo que permite crear instancias de ese tipo. Cada instancia de una clase puede tener atributos que mantienen su estado, así como métodos que permiten interactuar y modificar dicho estado.

Por ejemplo, si creamos una instancia de la clase Numero:
```python
    mi_numero = Numero(5)
    mi_numero.imprimir_num()  
```
Aquí, mi_numero es un objeto de la clase Numero con el estado inicial definido por el valor 5.

## Constructores
Un constructor es un método especial en las clases de programación orientada a objetos que se utiliza para inicializar objetos. En Python, este método es __init__(). El constructor se llama automáticamente al crear una nueva instancia de una clase, permitiendo la inicialización de los atributos del objeto.

Características de los constructores:

Automático: Se llama automáticamente al crear una instancia de una clase.
Inicialización de Atributos: Permite asignar valores iniciales a los atributos de la instancia.
Personalización: Puede aceptar parámetros para personalizar la nueva instancia del objeto.
Único por Clase: Cada clase tiene un único método __init__().
Por ejemplo:
```python
    class Persona:
        def __init__(self, nombre, edad):
            self.nombre = nombre
            self.edad = edad

        def saludar(self):
            print(f"Hola, me presento soy {self.nombre} y tengo {self.edad} años.")
```
Al crear una instancia de Persona:
```python
    luis = Persona("Luis", 24)
    luis.saludar() 
```
Aquí, el método __init__ inicializa los atributos nombre y edad para el objeto juan.

# List y Tuple
## Listas
Las listas son estructuras de datos que permiten almacenar una colección ordenada de elementos que pueden ser de diferentes tipos. Son mutables, lo que significa que se pueden modificar después de su creación. Python tiene un tipo de lista integrado llamado "list". Los literales de lista se escriben entre corchetes [ ]. Se pueden usar la función len() y los corchetes [ ] para acceder a los elementos.

### Creación de listas
Un patrón común es comenzar una lista como una lista vacía [] y luego usar métodos como append() o extend() para agregarle elementos:
```python
    mi_lista = []          # Empieza como una lista vacía
    mi_lista.append('a')   # Usamos .append('a') para agregar un solo valor 
    mi_lista.extend(['b', 'c'])   # Usamos .extend(['b', 'c']) para agregar múltiples valores
```
### Métodos para agregar elementos
append(): Añade un solo elemento al final de la lista.
extend(): Añade todos los elementos de un iterable (como otra lista) al final de la lista actual.
Por ejemplo:
```python
    mi_lista = [1, 2, 3]
    mi_lista.append(4)         # mi_lista ahora es [1, 2, 3, 4]
    mi_lista.extend([5, 6])    # mi_lista ahora es [1, 2, 3, 4, 5, 6]
```
### Acceso a los elementos
Si tenemos una lista a con 3 elementos almacenados en ella, podemos acceder a los mismos usando corchetes y un índice, que va desde 0 hasta n-1, siendo n el tamaño de la lista.
```python
    a = [10, 20, 30]
    print(a[0])  # Imprime: 10
    print(a[2])  # Imprime: 30
```
Se puede también acceder al último elemento usando el índice [-1].
```python
    print(a[-1])  # Imprime: 30
```
De la misma manera, podemos acceder al penúltimo elemento usando [-2].
```python
    print(a[-2])  # Imprime: 20
```
### Listas anidadas
Es posible tener listas anidadas, es decir, una lista dentro de otra lista. Para acceder a sus elementos, solo tenemos que usar corchetes [] tantas veces como niveles de anidado tengamos.

Por ejemplo:

```python
    anidada = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
    print(anidada[0][1])  # Imprime: 2
    print(anidada[2][0])  # Imprime: 7
```

En este ejemplo, anidada[0][1] accede al segundo elemento de la primera lista (que es 2), y anidada[2][0] accede al primer elemento de la tercera lista (que es 7).


## Tuplas

Las **tuplas** son muy similares a las listas, pero tienen dos diferencias clave:

1. **Inmutabilidad**: Una vez declaradas, no pueden ser modificadas.
2. **Sintaxis**: Se inicializan con paréntesis `()` en lugar de corchetes `[]`.

### Creación de tuplas

Puedes crear una tupla simplemente colocando los elementos entre paréntesis:

```python
mi_tupla = (1, 2, 3)
```

También es posible convertir una lista en una tupla usando la función `tuple()`:

```python
lista = [1, 2, 3]
tupla = tuple(lista)
print(type(tupla))  # <class 'tuple'>
print(tupla)        # (1, 2, 3)
```

### Iteración de tuplas

Se puede iterar sobre una tupla de la misma forma que se hace con las listas:

```python
tupla = (1, 2, 3)
for t in tupla:
    print(t)  # Imprime: 1, 2, 3
```

### Desempaquetado de tuplas

Puedes asignar el valor de una tupla con `n` elementos a `n` variables:

```python
l = (1, 2, 3)
x, y, z = l
print(x, y, z)  # Imprime: 1 2 3
```

Esta característica se llama desempaquetado de tuplas y es muy útil para asignar valores de manera concisa y clara.

# Glosario

### def
La palabra clave `def` en Python se usa para definir una función. La definición de la función no ejecuta el cuerpo de la función; esto se ejecuta solo cuando se llama a la función.

### __init__
En Python, `__init__` es un método de instancia que inicializa un objeto recién creado. Toma el objeto como su primer argumento (`self`), seguido de cualquier argumento adicional que deba pasarle.

### self
`self` representa la instancia de la clase. Al usar `self`, podemos acceder a los atributos y métodos de la clase en Python.

### for e in
En Python, existe una forma fácil de iterar una lista usando `for` e `in`. La forma es la siguiente:

```python
lista = [5, 4, 9, 2]
for elemento in lista:
    print(elemento)
# Salida: 5, 4, 9, 2
```

**Nota**: No agregues ni quites elementos de la lista durante la iteración.

### value in collection
Prueba si el valor está en la colección y muestra `True`/`False`.

```python
lista = ['larry', 'curly', 'moe']
if 'curly' in lista:
    print('yay')  # yay
```

### index()
Devuelve el índice en el que aparece un ítem (genera un error si no aparece).

```python
lista = ['larry', 'curly', 'moe']
print(lista.index('curly'))  # Salida: 1
```

### pop()
Extrae un ítem de la lista y lo borra.

```python
lista = ['larry', 'curly', 'moe']
elemento = lista.pop()
print(elemento)  # Salida: 'moe'
print(lista)     # Salida: ['larry', 'curly']
```

### count()
El método `count()` cuenta el número de veces que el objeto pasado como parámetro se encuentra en la lista.

```python
lista = ['larry', 'curly', 'moe', 'curly']
print(lista.count('curly'))  # Salida: 2
```

# Bibliografia
* https://docs.python.org/es/3/tutorial/classes.html
* https://developers.google.com/edu/python/lists?hl=es-419
* https://docs.python.org/es/3/tutorial/datastructures.html#more-on-lists
* https://ellibrodepython.com/tuplas-python