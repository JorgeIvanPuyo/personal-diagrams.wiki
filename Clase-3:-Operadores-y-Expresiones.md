### Objetivos de la Clase:
1. Comprender los operadores básicos en Python y cómo usarlos para crear expresiones.
2. Practicar operadores aritméticos, de comparación, lógicos y de asignación.
3. Aplicar estos operadores en expresiones que simulan cálculos básicos.

### Contenidos:
En Python, los operadores son símbolos especiales que se utilizan para realizar operaciones en uno o más valores. Los principales tipos de operadores en Python incluyen:

- **Operadores aritméticos**: Permiten realizar operaciones matemáticas básicas.
  - `+` (suma), `-` (resta), `*` (multiplicación), `/` (división), `**` (potencia), `%` (módulo), `//` (división entera)
- **Operadores de comparación**: Comparan dos valores y devuelven un valor booleano (`True` o `False`).
  - `==`, `!=`, `>`, `<`, `>=`, `<=`
- **Operadores lógicos**: Usados para combinar expresiones lógicas.
  - `and`, `or`, `not`
- **Operadores de asignación**: Asignan valores a las variables y permiten combinarlos con otros operadores.
  - `=`, `+=`, `-=`, `*=`, `/=`, `%=`

#### Expresiones:
Las expresiones son combinaciones de valores, variables y operadores que devuelven un valor. Es fundamental comprender cómo formar expresiones correctas para realizar cálculos y tomar decisiones.

### Ejercicio Principal:
**Ejercicio: Crear una calculadora de descuentos**

1. Crear un archivo llamado `calculadora_descuentos.py`.
2. Pedir al usuario el precio de un producto y el porcentaje de descuento que desea aplicar:
   ```python
   precio = float(input("Introduce el precio del producto: "))
   descuento = float(input("Introduce el porcentaje de descuento: "))
   ```  
3. Calcular el precio final después de aplicar el descuento, utilizando operadores aritméticos:
   ```python
   precio_final = precio - (precio * descuento / 100)
   ```  
4. Mostrar el precio original, el porcentaje de descuento y el precio final:  
   ```python
   print(f"Precio original: ${precio}")
   print(f"Descuento aplicado: {descuento}%")
   print(f"Precio final: ${precio_final}")
   ```
5. Expansión del Ejercicio: 
   * Agregar una condición para verificar si el descuento es mayor que el 50%, mostrando un mensaje especial: "¡Gran descuento aplicado!"
   * Introducir operadores de comparación (>, <) y lógicos (and, or) para combinar condiciones.  
6. Tip de Utilidad:

   * Los operadores de comparación y lógicos son fundamentales en la toma de decisiones. Combinarlos con aritmética permite crear funciones complejas de 
   manera sencilla.

#### Tema de TI Actual:
Los operadores y las expresiones son esenciales en el desarrollo de software, pues permiten definir la lógica de negocio. Por ejemplo, en una aplicación de comercio electrónico, el cálculo de precios, descuentos e impuestos se logra mediante operadores y expresiones. En general, son vitales en cualquier software que requiera cálculos, análisis de datos o automatización de procesos.