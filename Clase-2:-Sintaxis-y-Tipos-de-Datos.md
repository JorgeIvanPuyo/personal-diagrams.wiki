# Clase 2: Sintaxis y Tipos de Datos

### Objetivos de la Clase:
1. Comprender la sintaxis básica de Python y el flujo de código.
2. Explorar los tipos de datos fundamentales en Python y sus usos.
3. Declarar variables y mostrar sus valores.

### Contenidos:
Python es dinámico en cuanto a su tipado, lo cual significa que no es necesario declarar el tipo de variable antes de usarla. Sin embargo, comprender los tipos de datos fundamentales es crucial para escribir código claro y eficiente. Los tipos básicos incluyen:
   - `int` (entero) para números enteros.
   - `float` (flotante) para números decimales.
   - `str` (cadena) para texto.
   - `bool` (booleano) para valores lógicos de `True` o `False`.

#### Declaración de Variables:
1. Explicar cómo declarar variables en Python sin necesidad de definir su tipo.
2. Mencionar que el tipo se asigna de forma implícita según el valor.

### Ejercicio Principal:
**Ejercicio: Declaración y uso de variables**

1. Crear un archivo llamado `tipos_de_datos.py`.
2. Declarar varias variables de diferentes tipos de datos:
   ```python
   nombre = "Jorge"
   edad = 35
   altura = 1.75
   es_ingeniero = True
   ```  
3. Imprimir las variables y sus tipos usando la función type() para ver cómo Python infiere el tipo de cada una:  
```python
   print("Nombre:", nombre)
   print("Edad:", edad)
   print("Altura:", altura)
   print("Es Ingeniero:", es_ingeniero)

   # Ver los tipos
   print("Tipo de nombre:", type(nombre))
   print("Tipo de edad:", type(edad))
   print("Tipo de altura:", type(altura))
   print("Tipo de es_ingeniero:", type(es_ingeniero))

   ```  
4. Expansión del Ejercicio:

Pedir al estudiante que cambie los valores de cada variable para observar cómo Python ajusta el tipo automáticamente.
Explicar el error si se intenta sumar una str con un int, reforzando la importancia de entender los tipos de datos.
Tip de Utilidad:

Python hace uso de la inferencia de tipos, lo cual facilita el desarrollo, pero es importante entender los tipos para evitar errores de lógica en operaciones.

### Tema de TI Actual:  
Los tipos de datos son fundamentales en el desarrollo de software porque cada sistema debe gestionar diferentes tipos de información. En aplicaciones empresariales, manejar correctamente los tipos de datos asegura que los procesos operen correctamente al transferir datos entre sistemas, hacer cálculos precisos, y almacenar la información adecuadamente. Python facilita esta gestión, haciéndolo ideal para proyectos de TI que involucran diferentes tipos de información en procesamiento de datos, creación de APIs y comunicación entre servicios.