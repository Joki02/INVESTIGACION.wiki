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
![](https://github.com/Joki02/INVESTIGACION/blob/main/ARCHIVOS/cap_scala_ejemplo.PNG)

**Java:**


```hola
import java.util.function.BiFunction;
BiFunction<Integer, Integer, Integer> suma = (a, b) -> a + b;
System.out.println(suma.apply(3, 4)); // Imprime 7

```
![](https://github.com/Joki02/INVESTIGACION/blob/main/ARCHIVOS/cap_java_ejemplo.PNG)

**Python:**


```hola
suma = lambda a, b: a + b
print(suma(3, 4)) # Imprime 7

```
![](https://github.com/Joki02/INVESTIGACION/blob/main/ARCHIVOS/cap_python_ejemplo.PNG)
### Explicar las principales características:

**Ausencia de un nombre:**
Las funciones anónimas, como su nombre indica, no tienen un identificador explícito. Esto significa que no se les asigna un nombre específico y, por lo tanto, no se pueden invocar directamente por un nombre en el código. Se definen en el lugar donde se necesitan y se utilizan inmediatamente.

**Capacidad de ser usadas como argumentos:** 
Esto es especialmente útil en la programación funcional, donde las funciones son tratadas como ciudadanos de primera clase. Las funciones anónimas pueden ser pasadas a funciones de orden superior, como map, filter, reduce, el cual map ya se ha utilizando en prácticas en clases.

**Empleo en programación funcional:** 
Las funciones anónimas son fundamentales en la programación funcional. Permiten la creación de funciones rápidas y específicas que se pueden utilizar en operaciones de transformación y procesamiento de datos. En la programación funcional, las funciones anónimas se utilizan comúnmente para definir comportamientos específicos sin la necesidad de crear funciones nombradas, lo que facilita la escritura de código más limpio y modular.

### 3. Implementación y Ejemplos
Proporcionar ejemplos de funciones anónimas en:

#### Scala
```hola
object Main extends App {
  val numeros = List(1, 2, 3, 4)

  // map: duplicar cada número
  val dobles = numeros.map(x => x * 2)
  println(s"Duplicando los números: $dobles") // Imprime List(2, 4, 6, 8)

  // filter: encontrar los números pares
  val pares = numeros.filter(x => x % 2 == 0)
  println(s"Números pares: $pares") // Imprime List(2, 4)

  // reduce: sumar todos los números
  val sumaTotal = numeros.reduce((a, b) => a + b)
  println(s"Suma total: $sumaTotal") // Imprime 10
}

```
![](https://github.com/Joki02/INVESTIGACION/blob/main/ARCHIVOS/scala2.PNG)

**Explicación:**

object Main extends App: En Scala, todo el código debe estar dentro de una clase o un objeto. Aquí, Main es un objeto que extiende App, lo que permite ejecutar el código directamente.

val numeros = List(1, 2, 3, 4): Define una lista de números.

val dobles = numeros.map(x => x * 2): Aplica la función anónima x => x * 2 a cada número en la lista numeros, duplicando cada valor.

println(s"Duplicando los números: $dobles"): Imprime la lista de números duplicados.

val pares = numeros.filter(x => x % 2 == 0): Selecciona solo los números pares de la lista numeros.

println(s"Números pares: $pares"): Imprime la lista de números pares.

val sumaTotal = numeros.reduce((a, b) => a + b): Suma todos los números de la lista numeros.

println(s"Suma total: $sumaTotal"): Imprime la suma total de los números.

## Java

```hola
import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;

public class Main {
    public static void main(String[] args) {
        List<Integer> numeros = Arrays.asList(1, 2, 3, 4);

        // map: duplicar cada número
        List<Integer> dobles = numeros.stream().map(x -> x * 2).collect(Collectors.toList());
        System.out.println("Duplicando los números: " + dobles); // Imprime [2, 4, 6, 8]

        // filter: encontrar los números pares
        List<Integer> pares = numeros.stream().filter(x -> x % 2 == 0).collect(Collectors.toList());
        System.out.println("Números pares: " + pares); // Imprime [2, 4]

        // reduce: sumar todos los números
        int sumaTotal = numeros.stream().reduce(0, (a, b) -> a + b);
        System.out.println("Suma total: " + sumaTotal); // Imprime 10
    }
}

```
![](https://github.com/Joki02/INVESTIGACION/blob/main/ARCHIVOS/java2.PNG)

**Explicación:**

public class Main: En Java, todo el código debe estar dentro de una clase. Aquí, Main es la clase principal.

public static void main(String[] args): Este es el punto de entrada del programa. El método main se ejecuta cuando se inicia el programa.

List<Integer> numeros = Arrays.asList(1, 2, 3, 4): Define una lista de números.

List<Integer> dobles = numeros.stream().map(x -> x * 2).collect(Collectors.toList()): Aplica la expresión lambda x -> x * 2 a cada número en el stream numeros, duplicando cada valor.

System.out.println("Duplicando los números: " + dobles): Imprime la lista de números duplicados.

List<Integer> pares = numeros.stream().filter(x -> x % 2 == 0).collect(Collectors.toList()): Selecciona solo los números pares del stream numeros.
System.out.println("Números pares: " + pares): Imprime la lista de números pares.

int sumaTotal = numeros.stream().reduce(0, (a, b) -> a + b): Suma todos los números del stream numeros.

System.out.println("Suma total: " + sumaTotal): Imprime la suma total de los números.

## Python


```hola
numeros = [1, 2, 3, 4]

# map: duplicar cada número
dobles = list(map(lambda x: x * 2, numeros))
print(f"Duplicando los números: {dobles}") # Imprime [2, 4, 6, 8]

# filter: encontrar los números pares
pares = list(filter(lambda x: x % 2 == 0, numeros))
print(f"Números pares: {pares}") # Imprime [2, 4]

# reduce: sumar todos los números
from functools import reduce
suma_total = reduce(lambda a, b: a + b, numeros)
print(f"Suma total: {suma_total}") # Imprime 10
```
![](https://github.com/Joki02/INVESTIGACION/blob/main/ARCHIVOS/python2.PNG)

**Explicación:**


map: duplicar cada número: Los comentarios en Python se escriben con #.

numeros = [1, 2, 3, 4]: Define una lista de números.

dobles = list(map(lambda x: x * 2, numeros)): Aplica la función lambda lambda x: x * 2 a cada número en la lista numeros, duplicando cada valor.

print(f"Duplicando los números: {dobles}"): Imprime la lista de números duplicados.

pares = list(filter(lambda x: x % 2 == 0, numeros)): Selecciona solo los números pares de la lista numeros.

print(f"Números pares: {pares}"): Imprime la lista de números pares.

from functools import reduce: Importa la función reduce del módulo functools.

suma_total = reduce(lambda a, b: a + b, numeros): Suma todos los números de la lista numeros.

print(f"Suma total: {suma_total}"): Imprime la suma total de los números.

## 4. Análisis Comparativo
Elaborar una tabla comparativa que incluya:
- Sintaxis en cada lenguaje
- Características específicas de cada implementación
- Limitaciones en cada lenguaje
- Ventajas y desventajas

#### Comparativa de Funciones Anónimas en Scala, Java y Python

| Aspecto                     | Scala                        | Java                         | Python                       | Explicación                                                                                                                                               |
|-----------------------------|------------------------------|------------------------------|------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Sintaxis**                | `(x: Int) => x + 1`          | `(a, b) -> a + b`            | `lambda x: x + 1`            | Scala utiliza `=>` para definir funciones anónimas. Java utiliza `->` en expresiones lambda. Python utiliza `lambda` para definir funciones anónimas.      |
| **Características específicas** | - Sintaxis ligera y concisa<br>- Soporte nativo para programación funcional | - Introducidas en Java 8<br>- Uso de interfaces funcionales | - Muy flexibles y fáciles de usar<br>- Integración con funciones de orden superior | Scala ofrece una sintaxis ligera y soporte nativo para programación funcional. Java introdujo las expresiones lambda en Java 8. Python tiene funciones lambda muy flexibles. |
| **Limitaciones**            | - Puede ser menos intuitivo para principiantes<br>- Requiere conocimiento de tipos y funciones | - Verbosidad en comparación con otros lenguajes<br>- Requiere Java 8 o superior | - Menor rendimiento en comparación con funciones definidas<br>- No soporta declaraciones complejas | Scala puede ser menos intuitivo para principiantes. Java es más verboso y requiere Java 8 o superior. Python tiene menor rendimiento y no soporta declaraciones complejas. |
| **Ventajas**                | - Integración fluida con colecciones<br>- Facilita la programación funcional | - Amplio soporte en el ecosistema Java<br>- Facilita la programación funcional | - Sintaxis simple y directa<br>- Ideal para scripts y tareas rápidas | Scala facilita la programación funcional e integración con colecciones. Java tiene amplio soporte en el ecosistema y facilita la programación funcional. Python tiene una sintaxis simple y es ideal para scripts rápidos. |
| **Desventajas**             | - Puede ser complejo para depurar<br>- Requiere familiaridad con la sintaxis | - Verbosidad y necesidad de interfaces<br>- Menos conciso que otros lenguajes | - Menor rendimiento en algunos casos<br>- Limitaciones en la definición de funciones complejas | Scala puede ser complejo para depurar. Java es verboso y menos conciso que otros lenguajes. Python tiene menor rendimiento y limitaciones en funciones complejas. |

## 5. Aplicaciones Prácticas

#### Uso en procesamiento de listas y colecciones
Las funciones anónimas son muy útiles para realizar operaciones sobre listas y colecciones de datos. Aquí tienes algunos ejemplos de cómo se pueden utilizar:

**Mapeo: Transformar cada elemento de una lista.**

**Python**
```hola
numeros = [1, 2, 3, 4]
dobles = list(map(lambda x: x * 2, numeros))
print(dobles)  # Imprime [2, 4, 6, 8]
```
![](https://github.com/Joki02/INVESTIGACION/blob/main/ARCHIVOS/cap2_ejemplo_python.PNG)
**Filtrado: Seleccionar elementos que cumplen una condición.**

**Java:**

```hola
import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;

public class Main {
    public static void main(String[] args) {
        List<Integer> numeros = Arrays.asList(1, 2, 3, 4);

        List<Integer> pares = numeros.stream().filter(x -> x % 2 == 0).collect(Collectors.toList());
        System.out.println(pares);  // Imprime [2, 4]
    }
}
```
![](https://github.com/Joki02/INVESTIGACION/blob/main/ARCHIVOS/cap2_ejemplo_java.PNG)

**Scala:**

```hola
object Main extends App {
  val numeros = List(1, 2, 3, 4)

  val sumaTotal = numeros.reduce((a, b) => a + b)
  println(s"Suma total: $sumaTotal")  // Imprime 10
}
```
![](https://github.com/Joki02/INVESTIGACION/blob/main/ARCHIVOS/cap_ejemplo2_scala.PNG)

**Implementación en APIs**
Las funciones anónimas se pueden utilizar en APIs para definir comportamientos personalizados sin necesidad de crear clases o métodos adicionales. Por ejemplo, en Java, puedes usar expresiones lambda para manejar eventos en una API gráfica:

**Java:**

```hola
button.addActionListener(e -> System.out.println("Botón presionado"));
```

***Muchos frameworks de programación funcional hacen un uso extensivo de funciones anónimas. Por ejemplo:**

Scala: En el framework Akka, las funciones anónimas se utilizan para definir actores y sus comportamientos.

**Scala:**

```hola
val actor = system.actorOf(Props(new Actor {
  def receive = {
    case msg: String => println(s"Mensaje recibido: $msg")
  }
}))
```
![](https://github.com/Joki02/INVESTIGACION/blob/main/ARCHIVOS/cap_ejemplo3_scala.PNG)

## Casos de uso en proyectos reales

**Procesamiento de datos:** Para transformar y filtrar grandes conjuntos de datos.

**Desarrollo web:** Para manejar eventos y definir comportamientos dinámicos en aplicaciones web.

**Automatización de tareas:** Para escribir scripts rápidos que realizan tareas específicas sin necesidad de definir funciones nombradas.

## Situaciones donde las funciones anónimas aportan ventajas significativas

**Concisión:** Permiten escribir código más compacto y legible.

**Flexibilidad:** Se pueden definir en el lugar donde se necesitan, lo que facilita la lectura y el mantenimiento del código.

**Eficiencia:** Reducen la necesidad de crear clases o métodos adicionales, lo que puede simplificar el diseño del software.

## Referencias

-[REFERENCIA 1](https://la.mathworks.com/help/matlab/matlab_prog/anonymous-functions.html)

-[REFERENCIA 2](https://www.geeksforgeeks.org/difference-between-anonymous-and-named-functions-in-javascript/)

-[REFERENCIA 3](https://scalajp.github.io/scala.github.com/es/tutorials/tour/anonymous-function-syntax.html)

-[REFERENCIA 4](https://docs.scala-lang.org/scala3/book/fun-anonymous-functions.html))

-[REFERENCIA 5](https://github.com/scala-desde-cero/7-programacion-funcional))

-[REFERENCIA 6](https://abalozz.es/funciones-anonimas-que-son-y-como-se-utilizan)

-[REFERENCIA 7](https://www.luisllamas.es/python-funciones-lambda/)

## ARCHIVOS

[ARCHIVOS DE PRUEBA Y EVIDENCIA](https://drive.google.com/drive/folders/1o5wwzR_Jem1_54vHdKAXrSoPNapLgKAt?usp=sharing)