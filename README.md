# Funciones que regresan valor en Python

**Fundamentos de Programación | Redes y Analítica de Datos | Semana 09**

## 1. ¿Por qué utilizar funciones que retornan valores?

Una función permite agrupar instrucciones para cumplir un objetivo específico. Cuando una función devuelve un resultado, otras partes del programa pueden utilizarlo sin tener que repetir las instrucciones que lo produjeron.

Imaginemos una oficina que recopila información de empleados y entrega una carpeta con los registros. La persona que recibe la carpeta puede revisarla, imprimirla, contar sus documentos o enviarla a otra oficina. La oficina que preparó la información no necesita decidir qué se hará posteriormente con ella. En programación, la instrucción `return` cumple un papel similar: entrega un resultado al código que llamó a la función.

En este ejemplo se separan dos responsabilidades: **generar una lista de registros de empleados** y **presentar esos registros en pantalla**. La primera pertenece a la función y la segunda al bloque principal del programa. Esta separación favorece la modularidad, la reutilización y el mantenimiento del código.

## 2. Problemática: generación de un reporte de empleados

Una organización necesita ingresar por teclado los nombres, apellidos y años de nacimiento de sus empleados. El usuario decide cuándo finalizar el ingreso de información. Por cada empleado se calcula una edad aproximada a partir del año de nacimiento y el año actual.

A diferencia de la solución basada en un procedimiento, en este caso se requiere que una función **devuelva una lista con la información de los empleados**. Posteriormente, el programa principal recibe esa lista, la recorre y muestra cada registro.

El archivo [`ejemplo.py`](ejemplo.py) implementa esta solución mediante la función `generar_reporte()`.

| Entrada | Proceso | Salida |
| --- | --- | --- |
| Nombre, apellido, año de nacimiento y opción para finalizar. | Capturar datos, calcular la edad aproximada, construir una cadena por empleado y agregarla a una lista. | La función retorna una lista de cadenas; el bloque principal muestra sus elementos en pantalla. |

## 3. Estructura general de la solución

| Componente | Responsabilidad |
| --- | --- |
| `import datetime` | Permitir consultar el año actual. |
| `def generar_reporte():` | Definir la función que recopila y organiza los registros. |
| `lista_final` | Almacenar las cadenas con información de cada empleado. |
| `while bandera:` | Repetir la captura de datos mientras el usuario desee continuar. |
| `return lista_final` | Entregar la lista construida a quien llamó a la función. |
| `if __name__ == "__main__":` | Controlar la ejecución del bloque principal. |
| `lista = generar_reporte()` | Llamar a la función y conservar el resultado. |
| `for i in lista:` | Recorrer los registros recibidos para mostrarlos. |

```mermaid
flowchart TD
    A[Inicio del archivo] --> B[Importar datetime]
    B --> C[Definir generar_reporte]
    C --> D{¿Ejecución directa?}
    D -->|No| E[Función disponible para importar]
    D -->|Sí| F[Llamar a generar_reporte]
    subgraph FUNCION[Función generar_reporte]
        G[Inicializar lista_final y bandera] --> H[Solicitar datos del empleado]
        H --> I[Calcular edad aproximada]
        I --> J[Formatear registro y agregarlo a la lista]
        J --> K[Solicitar opción]
        K --> L{¿Opción igual a 1?}
        L -->|No| H
        L -->|Sí| M[Retornar lista_final]
    end
    F --> G
    M --> N[Asignar resultado a lista]
    N --> O{¿Hay otro elemento?}
    O -->|Sí| P[Mostrar elemento]
    P --> O
    O -->|No| Q[Fin del programa]
```

## 4. Entendiendo el código paso a paso

### 4.1. Importación del módulo `datetime`

```python
import datetime
```

`datetime` forma parte de la biblioteca estándar de Python. En este programa se utiliza para obtener el año actual del sistema, sin necesidad de escribirlo manualmente ni instalar bibliotecas adicionales.

### 4.2. Definición de la función

```python
def generar_reporte():
```

| Elemento | Significado |
| --- | --- |
| `def` | Palabra reservada para definir una función. |
| `generar_reporte` | Nombre que identifica la función. |
| `()` | La función no declara parámetros. |
| `:` | Indica el inicio del bloque indentado. |

Definir una función no significa ejecutar sus instrucciones. Estas se ejecutan cuando se llama a la función mediante `generar_reporte()`.

En este ejemplo no se utilizan parámetros porque los datos se solicitan mediante `input()` dentro de la función. Sin embargo, una función que retorna valores también puede recibir parámetros.

### 4.3. Inicialización de la lista y la bandera

```python
lista_final = []
bandera = True
```

- `lista_final` es una lista inicialmente vacía. Funciona como una estructura de acumulación: cada nuevo empleado agrega un elemento.
- `bandera` es una variable booleana que controla la continuidad del ciclo repetitivo.

Ambas son variables locales de `generar_reporte()`. Cada llamada a la función crea una nueva lista y vuelve a inicializar la bandera.

### 4.4. Ciclo repetitivo e ingreso de información

```python
while bandera:
    nombre = input("Ingrese nombre de empleado: ")
    apellido = input("Ingrese apellido de empleado: ")
    anio_nacimiento = input("Ingrese año de nacimiento de empleado: ")
    anio_nacimiento = int(anio_nacimiento)
```

El ciclo `while` permite registrar una cantidad de empleados que no se conoce de antemano. Como `bandera` comienza con el valor `True`, se solicita información al menos una vez, suponiendo entradas válidas.

La función `input()` devuelve texto (`str`). El año de nacimiento se convierte a entero con `int()` porque se necesita realizar una resta.

### 4.5. Cálculo de la edad

```python
edad = datetime.datetime.now().year - anio_nacimiento
```

El programa obtiene el año actual y resta el año de nacimiento. Por ejemplo, si el año actual es 2026 y el empleado nació en 2000, el resultado es 26.

Este cálculo es aproximado: no considera el día ni el mes de nacimiento y, por tanto, puede corresponder a la edad que el empleado cumplirá durante el año.

### 4.6. Construcción de una cadena de texto por empleado

```python
datos_empleado = f"Nombre: {nombre}\n" \
                 f"Apellido: {apellido}\n" \
                 f"Edad: {edad}\n" \
                 f"----------||||--------\n"
```

Las *f-strings* incorporan valores de variables en una cadena de texto mediante llaves `{}`. El carácter `\n` representa un salto de línea y la barra invertida al final de cada línea permite continuar la expresión en la siguiente línea del archivo.

La variable `datos_empleado` contiene una sola cadena, aunque se visualice en varias líneas al imprimirla. Por ejemplo:

```text
Nombre: Ana
Apellido: Torres
Edad: 26
----------||||--------
```

Es importante identificar el tipo de dato: **cada empleado se representa mediante una cadena de texto (`str`), no mediante un diccionario ni una lista de campos separados**.

### 4.7. Almacenamiento de los registros en una lista

```python
lista_final.append(datos_empleado)
```

El método `append()` agrega un elemento al final de la lista. En cada iteración se agrega la cadena correspondiente a un empleado y se conservan los registros anteriores.

| Momento | Estado conceptual de `lista_final` | Cantidad de elementos |
| --- | --- | ---: |
| Antes del ciclo | `[]` | 0 |
| Después de registrar a Ana | `[registro_ana]` | 1 |
| Después de registrar a Luis | `[registro_ana, registro_luis]` | 2 |
| Después de registrar a María | `[registro_ana, registro_luis, registro_maria]` | 3 |

Los nombres `registro_ana`, `registro_luis` y `registro_maria` son etiquetas ilustrativas de las cadenas almacenadas, no variables adicionales del código original.

### 4.8. Control de finalización del ciclo

```python
opcion = input("Ingrese 1 si desea salir del ciclo: ")
opcion = int(opcion)

if opcion == 1:
    bandera = False
```

Si se ingresa el número `1`, la bandera cambia a `False` y el ciclo termina cuando se vuelve a evaluar su condición. Cualquier otro entero mantiene la bandera en `True`.

El registro se agrega a la lista **antes** de evaluar esta opción. Por lo tanto, el último empleado ingresado también forma parte del resultado.

## 5. La instrucción `return`: el concepto central

```python
return lista_final
```

Esta instrucción se encuentra dentro de la función, pero fuera del ciclo `while`. Por ello, se ejecuta una vez que el usuario ha decidido finalizar la captura de empleados. `return` termina la ejecución de la función y entrega la lista completa al código que la llamó.

```mermaid
flowchart LR
    A[Bloque principal] -->|Llamada| B[generar_reporte]
    B --> C[Construir lista_final]
    C -->|return lista_final| D[Resultado: lista de cadenas]
    D --> E[Variable lista del bloque principal]
    E --> F[Recorrer y mostrar registros]
```

La lista no se convierte en texto al retornarla. Se entrega como una estructura de datos de tipo `list`, cuyos elementos son cadenas (`str`). La variable local `lista_final` deja de estar disponible por su nombre fuera de la función, pero el objeto retornado puede seguir utilizándose.

### 5.1. ¿Qué sucede si `return` está dentro del ciclo?

Si se colocara dentro del `while` de modo que se ejecutara al final de la primera iteración, la función terminaría inmediatamente después de registrar al primer empleado. No permitiría continuar el ingreso como está previsto.

La indentación tiene un significado lógico: determina cuándo se ejecuta `return`.

### 5.2. ¿Qué sucede si se elimina `return`?

La función podría seguir solicitando datos y construyendo la lista local, pero al finalizar sin una instrucción `return` con valor devolvería `None`. La variable `lista` recibiría `None` y el `for` del programa principal produciría un `TypeError`, porque `None` no es iterable.

## 6. El bloque principal y la utilización del resultado

```python
if __name__ == "__main__":
    lista = generar_reporte()

    for i in lista:
        print(i)
```

### 6.1. ¿Qué significa `if __name__ == "__main__":`?

Python asigna automáticamente un valor a la variable especial `__name__`.

| Forma de utilizar el archivo | Valor de `__name__` en este ejemplo | ¿Se ejecuta el bloque principal? |
| --- | --- | --- |
| `python ejemplo.py` | `"__main__"` | Sí. |
| `import ejemplo` | `"ejemplo"` | No. |

Cuando se importa el archivo, Python ejecuta las instrucciones de nivel superior necesarias para cargar el módulo, como `import datetime` y la definición de la función. Sin embargo, no ejecuta el bloque protegido por la condición, de modo que no solicita datos ni imprime el reporte automáticamente.

### 6.2. Capturar el resultado de la función

```python
lista = generar_reporte()
```

Esta expresión realiza tres operaciones en orden:

1. Llama a `generar_reporte()`.
2. Espera a que el usuario complete el registro y la función retorne la lista.
3. Asigna el objeto retornado a la variable `lista`.

Los identificadores `lista_final` y `lista` son diferentes, pero la variable `lista` recibe el objeto que la función devuelve. No se crea automáticamente una copia de la lista por el hecho de retornar y asignar.

Aunque el comentario del código original sugiere que es necesario almacenar el resultado, esto **no es una obligación del lenguaje Python**. Es necesario conservarlo en una variable en esta solución porque se utiliza después. También se puede utilizar un retorno directamente en otra expresión, o ignorarlo si no se necesita.

### 6.3. Recorrer y presentar el resultado

```python
for i in lista:
    print(i)
```

El ciclo `for` recorre cada elemento de la lista retornada. La variable `i` representa la cadena correspondiente a un empleado, no un índice numérico. `print(i)` presenta esa cadena en la terminal.

Así, el `while` tiene la responsabilidad de registrar información y el `for` la de recorrer los registros ya recopilados.

## 7. Diferencia entre `print()` y `return`

| Característica | `print()` | `return` |
| --- | --- | --- |
| Propósito | Mostrar información, normalmente en la terminal. | Entregar un resultado a quien llamó a la función. |
| ¿Termina la función? | No, por sí solo. | Sí, al ejecutarse dentro de una función. |
| ¿Permite reutilizar el resultado de la función? | No por el simple hecho de mostrarlo. | Sí, permite utilizar el objeto retornado. |
| En este programa | `print(i)` | `return lista_final` |

Una función puede utilizar `print()` y `return` al mismo tiempo. En este caso, la presentación se realiza fuera de `generar_reporte()` para conservar la separación de responsabilidades.

### Comparación con el ejemplo de procedimientos de la Semana 09

| Aspecto | Ejemplo sin retorno de valor útil | Ejemplo con retorno de valor |
| --- | --- | --- |
| Nombre de la función | `generar_reporte()` | `generar_reporte()` |
| Acumulación de información | Cadena de texto. | Lista de cadenas. |
| Presentación | Dentro del procedimiento. | Fuera de la función, mediante `for`. |
| Resultado de la llamada | `None`, al finalizar sin retorno explícito. | Una lista con los registros. |
| Reutilización de los registros | No se entregan al código que llama. | Pueden utilizarse en otros procesos. |

El ejemplo de procedimientos está disponible en el [repositorio funciones-no-regresan-valor-01](https://github.com/fundamentos-programacion-redes-datos/funciones-no-regresan-valor-01).

## 8. Ejecución del programa

Desde una terminal ubicada en el directorio del repositorio:

```bash
python ejemplo.py
```

En sistemas donde el ejecutable de Python 3 se denomina `python3`:

```bash
python3 ejemplo.py
```

### Ejemplo de interacción

Suponiendo que el año del sistema sea 2026:

```text
Ingrese nombre de empleado: Ana
Ingrese apellido de empleado: Torres
Ingrese año de nacimiento de empleado: 2000
Ingrese 1 si desea salir del ciclo: 0
Ingrese nombre de empleado: Luis
Ingrese apellido de empleado: Pérez
Ingrese año de nacimiento de empleado: 1995
Ingrese 1 si desea salir del ciclo: 1
Nombre: Ana
Apellido: Torres
Edad: 26
----------||||--------

Nombre: Luis
Apellido: Pérez
Edad: 31
----------||||--------

```

El reporte se presenta al finalizar el ingreso de datos. Los saltos de línea adicionales se deben a que cada cadena termina en `\n` y `print()` añade otro salto de línea por defecto.

### ¿Cómo se representa internamente el resultado?

La lista que recibe el programa principal tiene una estructura equivalente a esta:

```python
[
    "Nombre: Ana\nApellido: Torres\nEdad: 26\n----------||||--------\n",
    "Nombre: Luis\nApellido: Pérez\nEdad: 31\n----------||||--------\n"
]
```

La lista contiene dos elementos y cada uno es una cadena con información de un empleado.

## 9. Reutilización desde otro archivo de Python

La estructura `if __name__ == "__main__":` permite importar `generar_reporte()` desde otro archivo ubicado en el mismo directorio, sin activar automáticamente el reporte del archivo original.

Por ejemplo, el siguiente fragmento ilustrativo puede utilizarse desde otro programa:

```python
from ejemplo import generar_reporte

registros = generar_reporte()
print(f"Cantidad de empleados registrados: {len(registros)}")
```

Aquí se invoca explícitamente la función, se recopilan los datos mediante teclado y se utiliza la lista retornada para contar los empleados, en lugar de imprimir cada registro. No se necesita modificar `ejemplo.py` para realizar esta operación.

Este fragmento es una demostración complementaria de reutilización, no un archivo existente del repositorio.

## 10. Integración de conocimientos previos

| Concepto | Aplicación dentro del ejemplo |
| --- | --- |
| Variables | Almacenar nombres, apellidos, años y edades. |
| Tipos de datos | Utilizar `str`, `int`, `bool` y `list`. |
| Operadores aritméticos | Calcular la edad mediante una resta. |
| Operadores relacionales | Comparar `opcion == 1`. |
| Condicionales | Controlar la finalización del ciclo y el punto de entrada. |
| Ciclo `while` | Capturar una cantidad variable de registros. |
| Ciclo `for` | Recorrer los registros retornados. |
| Acumulación de datos | Agregar cadenas a una lista con `append()`. |
| Funciones | Agrupar instrucciones con una responsabilidad definida. |
| Retorno de valores | Transferir la lista al código que la necesita. |
| Módulos | Utilizar `datetime` y permitir importar la función. |

## 11. Aplicaciones en Redes y Analítica de Datos

El principio de recopilar información en una función y devolverla para que otro componente decida qué hacer con ella es habitual en sistemas de información.

| Contexto | Posible resultado retornado | Uso posterior |
| --- | --- | --- |
| Monitoreo de redes | Lista de dispositivos detectados. | Mostrar, contar o verificar dispositivos. |
| Análisis de registros de red | Lista de eventos encontrados. | Filtrar eventos o generar alertas. |
| Analítica de datos | Colección de registros obtenidos de una fuente. | Calcular indicadores o preparar visualizaciones. |
| Automatización | Lista de resultados de una verificación. | Generar un informe o guardar evidencias. |

Estos son contextos ilustrativos del concepto, no funcionalidades implementadas en el programa de empleados.

## 12. Alcance y limitaciones de la solución

El ejemplo está orientado a comprender el retorno de valores y la organización del código. Conviene reconocer sus límites:

- Calcula la edad utilizando únicamente el año de nacimiento.
- No valida que los años ingresados sean razonables ni que los nombres estén completos.
- Una entrada no convertible a entero produce un `ValueError`.
- El ciclo solicita al menos un registro antes de ofrecer la opción de finalizar.
- La información se conserva en memoria; no se guarda en archivos ni en bases de datos.
- Los elementos retornados son cadenas ya formateadas, no registros con campos independientes, lo cual limita el análisis directo de atributos como la edad.
- Aunque devuelve datos, la función depende de `input()`; no es una función pura ni recibe los datos como parámetros.

Estas observaciones describen el código original y no implican cambios en su implementación.

## 13. Conclusión

El aprendizaje de funciones que retornan valores permite comprender que una parte del programa puede producir información y otra parte puede consumirla. En este ejemplo, `generar_reporte()` construye una lista, `return lista_final` entrega el resultado y el bloque principal decide cómo presentarlo.

La separación de responsabilidades, junto con el uso de `if __name__ == "__main__":`, facilita la reutilización de código y constituye una base para el desarrollo posterior de programas modulares, sistemas de procesamiento de datos y soluciones de automatización.

---

**Fuente:** [`ejemplo.py` del repositorio funciones-regresan-valor-01](https://github.com/fundamentos-programacion-redes-datos/funciones-regresan-valor-01/blob/main/ejemplo.py). Material explicativo de apoyo para la Semana 09.
