# Trabajo de Consulta: Funciones Anónimas
## Materia: Programación Funcional

### Objetivos
- Comprender el concepto de funciones anónimas en el contexto de la programación funcional.
- Investigar y documentar el uso y las características de las funciones anónimas en diferentes lenguajes de programación.
- Comparar la implementación de funciones anónimas en diferentes lenguajes de programación.
- Identificar casos prácticos de uso de funciones anónimas.

### Descripción
En este trabajo de consulta, deberán investigar a fondo el concepto de Funciones Anónimas. Esta actividad está orientada a comprender cómo se usan las funciones anónimas en programación funcional y cómo se aplican en distintos lenguajes de programación como Scala, Java y Python. El trabajo debe desarrollarse en formato markdown para luego ser entregado como una wiki en un repositorio de GitHub.

### Contenido del Trabajo

#### 1. Definición y Concepto de Funciones Anónimas
**Explicar qué son las funciones anónimas:**

Una función anónima es una función que no se almacena en un archivo de programa, pero se asocia con una variable cuyo tipo de datos es `function_handle`. Las funciones anónimas pueden aceptar varias entradas y devuelven una salida. Solo pueden contener una instrucción ejecutable.

**Diferenciar las funciones anónimas de las funciones normales o nombradas:**

- En JavaScript, las funciones anónimas (expresiones de función) son aquellas que se producen sin un nombre o identificador para referirse a ellas.
- Las funciones normales (declaración de función) que tienen un nombre o identificador para referirse a ellas se denominan funciones con nombre.
- Las funciones anónimas nunca se cargan (se cargan en la memoria durante la compilación).
- Las funciones nombradas se cargan en la memoria durante la compilación.
- Al invocar una función anónima, solo puedes llamarla después de la línea de declaración.
- Se puede invocar una función de nombre antes de la declaración.
- Las funciones anónimas pueden ser muy útiles al desarrollar IIFE (expresiones de funciones invocadas instantáneamente).
- Las funciones con nombre son más fáciles de reutilizar, lo que ayuda a la creación de código limpio.

**Analizar en qué situaciones resulta más conveniente utilizar funciones anónimas:**

Muchas funciones anónimas aceptan identificadores de funciones como entradas para que pueda evaluar funciones en un rango de valores. Puede crear identificadores para funciones anónimas o para funciones en archivos de programa. La ventaja de utilizar funciones anónimas es que no tiene que editar y mantener un archivo para una función que requiere solo una breve definición.

Además, las funciones anónimas permiten una mayor flexibilidad y concisión en la programación. Por ejemplo, puede definir rápidamente una función matemática simple directamente en el lugar donde se necesita, sin la sobrecarga de crear un archivo separado. Esto es especialmente útil para operaciones matemáticas o de procesamiento de datos que son específicas de un contexto particular y no se reutilizarán en otros lugares del código.


```hola
f = @(x) x.^2 + 2*x + 1;
resultado = f(3); % Devuelve 16 
```


#### 2. Características de las Funciones Anónimas
Sintaxis de las funciones anónimas en Scala, Java y Python:

**Scala:**


```hola
(x: Int) => x + 1

```


**Java:**


```hola
import java.util.function.BiFunction;
BiFunction<Integer, Integer, Integer> suma = (a, b) -> a + b;
System.out.println(suma.apply(3, 4)); // Imprime 7

```

**Python:**


```hola
suma = lambda a, b: a + b
print(suma(3, 4)) # Imprime 7

```

### Explicar las principales características:

**Ausencia de un nombre:**
Las funciones anónimas, como su nombre indica, no tienen un identificador explícito. Esto significa que no se les asigna un nombre específico y, por lo tanto, no se pueden invocar directamente por un nombre en el código. Se definen en el lugar donde se necesitan y se utilizan inmediatamente.

**Capacidad de ser usadas como argumentos:** 
Esto es especialmente útil en la programación funcional, donde las funciones son tratadas como ciudadanos de primera clase. Las funciones anónimas pueden ser pasadas a funciones de orden superior, como map, filter, reduce, el cual map ya se ha utilizando en prácticas en clases.

**Empleo en programación funcional:** 
Las funciones anónimas son fundamentales en la programación funcional. Permiten la creación de funciones rápidas y específicas que se pueden utilizar en operaciones de transformación y procesamiento de datos. En la programación funcional, las funciones anónimas se utilizan comúnmente para definir comportamientos específicos sin la necesidad de crear funciones nombradas, lo que facilita la escritura de código más limpio y modular.