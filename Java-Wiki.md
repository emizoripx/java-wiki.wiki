
  ## Table of Contents
  - [Interfaz Map y sus implementaciones](interfaz-map-implementaciones)
  - [Java Records](#java-records)
  - [Interfaz Queue](#interfaz-queue)
  - [Interfaz Deque](#interfaz-deque)
  - [Interfaz PriorityQueue](#interfaz-priorityqueue)
  - [Virtual Threads](#virtual-threads)
  - [Sequenced Collections](#java-21-sequenced-collections)

# Interfaz Map y sus implementaciones

## Interfaz Map
Es una interfaz que representa una estructura de datos clave valor. En otras palabras asocia un valor con una clave 
que permite recuperar ese valor utilizando la clave asociada.

Al ser una interfaz no podemos crear objetos.

[Ejemplos](https://github.com/emizoripx/java-wiki/tree/master/java/interface-map-e-implementaciones)

Las implementaciones de la interfaz Map son: HashMap, EnumMap, TreeMap, LinkedHashMap entre otras.


Ejemplo:

    import java.util.*;
    
    public class Main {
    public static void main(String[] args) {
    // Crear un Map utilizando HashMap
    Map<String, Integer> mapa = new HashMap<>();
    
            // Agregar elementos al mapa
            mapa.put("Juan", 25);
            mapa.put("María", 30);
            mapa.put("Pedro", 28);
    
            // Obtener el valor asociado a una clave
            int edadMaria = mapa.get("María");
            System.out.println("La edad de María es: " + edadMaria);
    
            // Iterar sobre las claves del mapa
            for (String nombre : mapa.keySet()) {
                System.out.println("Nombre: " + nombre + ", Edad: " + mapa.get(nombre));
            }
        }
    }

El ejemplo crea un Map usando la implementacion HashMap que asocia nombres de personas con sus edades,
la manera de agregar valores a tu map es usando el metodo put(), para recuperar el valor se usa el metodo get(),
finalente para imprimir todos los valores del map usamos el metod keySet

### Métodos De Mapa
La interfaz Map incluye todos los métodos del Collection interfaz. Es porque Collection es una súper interfaz de Map .

Además de los métodos disponibles en el Collection interfaz, el Map La interfaz también incluye los siguientes métodos:

- **put(K, V)** - Inserta la asociación de una clave K y un valor V en el mapa. Si la clave ya está presente, el nuevo valor reemplaza el valor anterior.
- **putAll()** - Inserta todas las entradas del mapa especificado en este mapa.
- **putIfAbsent(K, V)** - Inserta la asociación si la clave K aún no está asociado con el valor V .
- **get(K)** - Devuelve el valor asociado a la clave especificada K . Si no se encuentra la clave, devuelve null .
- **getOrDefault(K, valor predeterminado)** - Devuelve el valor asociado a la clave especificada K . Si no se encuentra la clave, devuelve el defaultValue .
- **containsKey(K)** - Comprueba si la clave especificada K está presente en el mapa o no.
- **containsValue(V)** - Comprueba si el valor especificado V está presente en el mapa o no.
- **replace(K, V)** - Reemplazar el valor de la clave K con el nuevo valor especificado V .
- **replace(K, valor anterior, valor nuevo)** - Reemplaza el valor de la clave K con el nuevo valor nuevoValor solo si la clave K está asociado con el valor oldValue .
- **remove(K)** - Elimina la entrada del mapa representada por la clave K .
- **remove(K, V)** - Elimina la entrada del mapa que tiene clave K asociado con el valor V .
- **keySet()** - Devuelve un conjunto de todas las claves presentes en un mapa.
- **values()** - Devuelve un conjunto de todos los valores presentes en un mapa.
- **entrySet()** - Devuelve un conjunto de todas las asignaciones clave/valor presentes en un mapa.

## Implementaciones

### **HashMap** 
Es la implementación más utilizada de la interfaz Map. Almacena los pares clave-valor en una tabla hash, lo que proporciona un acceso rápido a los elementos. No garantiza el orden de los elementos.

#### Ventajas
- Alta velocidad de búsqueda y recuperación: HashMap proporciona un acceso rápido a los elementos a través de la tabla hash, lo que lo hace ideal para operaciones de búsqueda y recuperación.
- Eficiencia en el uso de memoria: HashMap tiene un consumo de memoria eficiente y es adecuado para grandes conjuntos de datos.

#### Desventajas
- No ordenado: Los elementos en un HashMap no tienen un orden predecible. Si necesitas iterar sobre los elementos en un orden específico, como el orden de inserción o un orden basado en la clave, un HashMap no será adecuado.
- Sincronización: HashMap no es sincronizado, lo que significa que no es seguro para subprocesos. Si necesitas un Map que pueda ser accedido concurrentemente por múltiples hilos, tendrás que sincronizar manualmente el acceso 
a través de bloqueos o utilizar una implementación sincronizada como Collections.synchronizedMap().

**Cuando usar?**

- Se utiliza comúnmente cuando no se requiere un orden específico de los elementos.
- Proporciona un acceso rápido a los elementos a través de la tabla hash.
- Es adecuado para la mayoría de las situaciones generales donde la clave no necesita un orden particular.


### EnumMap
Es una implementación especializada de la interfaz Map en Java que está diseñada para su uso con tipos de enumeración (enum). Esta implementación está altamente optimizada para el rendimiento y el uso eficiente de la memoria cuando se utiliza con enumeraciones como claves.

#### Ventajas
- Eficiencia y rendimiento optimizados: EnumMap está altamente optimizado para trabajar con tipos de enumeración como claves, lo que significa que proporciona un rendimiento rápido y eficiente en comparación con otras implementaciones de Map cuando se utilizan enumeraciones.
- Uso eficiente de la memoria: Debido a su implementación interna especializada, EnumMap puede ser más eficiente en el uso de la memoria en comparación con otras implementaciones de Map, especialmente cuando se trabaja con un gran número de claves de enumeración.
- Ordenamiento natural de claves: EnumMap mantiene un orden natural de las claves basado en el orden en que las constantes de la enumeración están declaradas en el código fuente. Esto puede ser útil si necesitas iterar sobre las claves en un orden específico.
- Tipo seguro: Al utilizar enumeraciones como claves, EnumMap proporciona un alto nivel de seguridad de tipos. Esto significa que puedes evitar errores de programación relacionados con tipos al utilizar EnumMap.

#### Desventajas
- Limitado a enumeraciones como claves: La principal desventaja de EnumMap es que está diseñado específicamente para trabajar con tipos de enumeración como claves. Esto significa que no puedes utilizar EnumMap con otros tipos de claves, como cadenas o números.
- No permite claves nulas: EnumMap no permite claves nulas, ya que está diseñado para trabajar con enumeraciones, donde cada constante de la enumeración es una clave válida. Si necesitas permitir claves nulas, EnumMap no sería la elección adecuada.
- Requiere que las claves sean constantes de enumeración: Para utilizar EnumMap, debes tener una enumeración definida con un conjunto fijo de constantes. Si no tienes una enumeración adecuada, EnumMap no sería útil en tu caso.

**Cuando usar?**
- Asociación de datos con constantes de enumeración: Si tienes una enumeración que representa un conjunto fijo de constantes relacionadas y necesitas asociar algún tipo de datos con cada una de esas constantes, EnumMap es una elección natural. Por ejemplo, días de la semana, meses del año, tipos de moneda, etc.
- Eficiencia y rendimiento: Cuando estás trabajando con enumeraciones como claves, EnumMap puede proporcionar un rendimiento superior y un uso más eficiente de la memoria en comparación con otras implementaciones de Map. Si la eficiencia es una preocupación y estás trabajando exclusivamente con enumeraciones, EnumMap es una opción sólida.
- Seguridad de tipos: EnumMap ofrece un alto nivel de seguridad de tipos, ya que garantiza que solo se puedan utilizar constantes válidas de la enumeración como claves. Esto puede ayudar a evitar errores de programación relacionados con tipos al asociar datos con enumeraciones.
- Ordenamiento natural de claves: Si necesitas mantener un orden natural de las claves basado en el orden de declaración en la enumeración, EnumMap es una buena elección. Puedes confiar en que las iteraciones sobre un EnumMap proporcionarán los elementos en el orden en que fueron declarados en la enumeración.

### **TreeMap** 
Implementa la interfaz NavigableMap y utiliza un árbol rojo-negro para almacenar los pares clave-valor. Garantiza un ordenamiento natural de las claves o permite especificar un comparador personalizado para el ordenamiento.

#### Ventajas
- Ordenamiento natural o personalizado: TreeMap garantiza un ordenamiento natural de las claves o permite especificar un comparador personalizado para el ordenamiento, lo que lo hace útil en situaciones donde se necesita un orden específico de los elementos.
- Eficiencia en operaciones ordenadas: TreeMap proporciona operaciones de búsqueda, inserción y eliminación eficientes en conjuntos de datos ordenados.

#### Desventajas
- Rendimiento de inserción y eliminación: Aunque TreeMap proporciona un ordenamiento natural de las claves o un ordenamiento personalizado, las operaciones de inserción y eliminación son más lentas en comparación con HashMap. Esto se debe a la necesidad de mantener la estructura del árbol rojo-negro para garantizar el orden.
- Uso de memoria: TreeMap puede consumir más memoria que HashMap debido a la estructura del árbol rojo-negro, especialmente cuando el mapa contiene una gran cantidad de elementos.

**Cuando usar?**

- Se utiliza cuando necesitas un ordenamiento natural de las claves o un ordenamiento personalizado definido por un comparador.
- Útil cuando necesitas iterar sobre los elementos en un orden específico, como orden alfabético o numérico.

### **LinkedHashMap**
Esta implementación mantiene un orden de inserción de los elementos, además de permitir un acceso rápido a través de una estructura de lista doblemente enlazada. Combina las características de HashMap con un registro del orden de inserción.

#### Ventajas
- Mantenimiento del orden de inserción: LinkedHashMap mantiene el orden de inserción de los elementos, lo que es útil cuando necesitas iterar sobre los elementos en el mismo orden en que fueron insertados.
- Rendimiento predecible en operaciones de iteración: LinkedHashMap proporciona un rendimiento predecible en operaciones de iteración y es más rápido que TreeMap en operaciones que no requieren ordenamiento.

#### Desventajas
- Consumo de memoria: LinkedHashMap puede consumir más memoria que HashMap debido a la necesidad de mantener una lista doblemente enlazada para mantener el orden de inserción.
- Rendimiento de iteración: Aunque LinkedHashMap mantiene el orden de inserción, las operaciones de iteración pueden ser ligeramente más lentas que en HashMap debido al mantenimiento de la lista enlazada.

**Cuando usar?**

- Se utiliza cuando necesitas mantener el orden de inserción de los elementos.
- Útil cuando necesitas iterar sobre los elementos en el mismo orden en que fueron insertados.
- También proporciona un acceso rápido a los elementos a través de la tabla hash.

### **ConcurrentHashMap** 
Es una versión concurrente de HashMap, diseñada para admitir operaciones concurrentes sin bloqueos. Proporciona un alto rendimiento para aplicaciones con múltiples hilos de ejecución.

#### Ventajas
- Acceso seguro para subprocesos: ConcurrentHashMap proporciona acceso seguro para subprocesos sin necesidad de sincronización adicional, lo que lo hace ideal para entornos de programación concurrente.
- Alto rendimiento en operaciones concurrentes: ConcurrentHashMap proporciona un alto rendimiento para operaciones concurrentes sin bloqueos, lo que lo hace adecuado para aplicaciones con múltiples hilos de ejecución.

#### Desventajas
- Complejidad de uso: Aunque ConcurrentHashMap proporciona acceso seguro para subprocesos sin necesidad de sincronización adicional, su uso correcto puede ser más complejo que otras implementaciones debido a las garantías de consistencia débil y la necesidad de comprender los detalles de su comportamiento concurrente.

**Cuando usar?**

- Se utiliza en entornos multi-hilo donde múltiples hilos pueden acceder y modificar el mapa concurrentemente.
- Proporciona un alto rendimiento para operaciones concurrentes sin bloqueos.
- Útil cuando se necesita una estructura de datos de mapa segura para hilos.

### **WeakHashMap**
Implementa una tabla hash basada en referencias débiles. Las claves en un WeakHashMap son referencias débiles, lo que significa que pueden ser recolectadas por el recolector de basura si no hay otras referencias fuertes a ellas.

#### Ventajas
- Asociación de información con objetos débiles: WeakHashMap es útil para asociar información con objetos que pueden ser recolectados por el recolector de basura cuando ya no son referenciados, lo que facilita la gestión de memoria en ciertos escenarios.

#### Desventajas
- Recogida de basura: Aunque WeakHashMap es útil para asociar información con objetos que pueden ser recolectados por el recolector de basura, debes tener cuidado al usarlo, ya que las entradas débiles pueden ser eliminadas en cualquier momento durante la recolección de basura, lo que puede afectar el comportamiento esperado de tu aplicación.

**Cuando usar?**

- Se utiliza cuando necesitas asociar información con objetos que pueden ser recolectados por el recolector de basura cuando ya no son referenciados.
- Útil para implementar cachés o estructuras de datos donde los objetos deben ser eliminados cuando no están en uso.

### **IdentityHashMap** 
Es una implementación de Map que compara las claves utilizando el operador de identidad (==) en lugar del método equals(). Es útil en situaciones donde la igualdad de objetos se define por su identidad en lugar de su estado.

#### Ventajas
- Comparación basada en identidad: IdentityHashMap compara las claves utilizando la identidad (==) en lugar del método equals(), lo que lo hace útil en situaciones donde la igualdad de objetos se define por su identidad en lugar de su estado.

#### Desventajas
- Comparación basada en identidad: IdentityHashMap compara las claves utilizando la identidad (==) en lugar del método equals(). Esto puede llevar a resultados inesperados si estás acostumbrado a usar la igualdad basada en el método equals() y no tienes en cuenta la identidad de los objetos.

**Cuando usar?**

- Se utiliza cuando necesitas comparar las claves utilizando la identidad de los objetos (operador ==) en lugar del método equals().
- Útil en situaciones donde la igualdad de objetos se define por su identidad en lugar de su estado.


# Java Records
[Ejemplos](https://github.com/emizoripx/java-wiki/tree/master/java-records)

## ¿Qué son los Java Records?

Son un tipo de datos especial para crear objetos inmutables.
- Introducidos en Java 14 y confirmados como característica permanente en Java 16.
- Permiten la creación de objetos inmutables de forma concisa.
- Diseñados para representar datos simples de una manera más compacta que las clases tradicionales.

## Propósito
Normalmente, escribimos clases para simplemente contener datos, resultados de consultas o información de un servicio.
- Facilitar la creación de objetos inmutables.
- Reducir la verbosidad del código al definir clases de datos.
- Mejorar la legibilidad y mantenibilidad del código.

## Características de los Java Records
- Atributos finales e inmutables.
- Métodos equals, hashCode y toString generados automáticamente.
- Sintaxis concisa y legible.
- No permiten herencia, pero pueden implementar interfaces.
- Útiles para DTOs y representación de datos simples.

### Ejemplo
```java
package com.mcalvaro.records;
 
public record CategoryRecord( int categoryId, String name) {
 
}

```


# Interfaz Queue
[Ejemplos](https://github.com/emizoripx/java-wiki/tree/master/java-queue-deque)

- Una cola es una estructura de datos abstractos lineales con el orden particular de realizar operaciones: primero en entrar, primero en salir (FIFO).

![](https://cdn.codegym.cc/images/article/dce95449-a469-416c-8bb5-e7f2c820e2eb/512.webp)

- Queue en Java es una interfaz. La interfaz Queue tiene 2 superinterfaces, 4 interfaces diferentes que heredan de la cola
y una lista de clases que lo implementan.


### Superinterfaces
- `Colección<E>`
- `Iterable<E>`

### Subinterfaces
- `Deque<E>`
- `BlockingDeque<E>`
- `BlockingQueue<E>`
- `TransferQueue<E>`
### Implementaciones Conocidas
- `LinkedList`                  
- `PriorityQueue`
- `AbstractQueue`
- `ArrayBlockingQueue`
- `ArrayDeque`
- `ConcurrentLinkedDeque`
- `ConcurrentLinkedQueue`
- `DelayQueue`
- `LinkedBlockingDeque`
- `LinkedBlockingQueue`
- `LinkedTransferQueue`
- `PriorityBlockingQueue`
- `SynchronousQueue`

![](https://media.geeksforgeeks.org/wp-content/cdn-uploads/20200903183026/Queue-Deque-PriorityQueue-In-Java.png)

> La interfaz Queue está presente en el paquete java.util, se utiliza para contener los elementos que están a punto de procesarse en orden FIFO (primero en entrar, primero en salir)
> - Es una lista ordenada de objetos
- En Java, la interfaz Queue es un subtipo de la interfaz Collection y representa una colección de elementos en un orden específico

Al ser una interfaz, la cola necesita una clase concreta para la declaración y las clases más comunes son `PriorityQueue` y `LinkedList` en Java.
> Tenga en cuenta que ninguna de estas implementaciones es segura para subprocesos. `PriorityBlockingQueue` es una implementación alternativa si se necesita una implementación segura para subprocesos.

## Crear un Cola

```java
package com.mcalvaro;

import java.util.LinkedList;
import java.util.Queue;

public class MainApplication {
    public static void main(String[] args) {
        System.out.println("Queue Interface");

        Queue<String> queue = new LinkedList<>();
    }
}

```
- La interfaz Queue proporciona varios métodos para agregar, eliminar e inspeccionar elementos en la cola
    - `add(element)` -> Agrega un elemento al final de la cola. Si la cola está llena, genera una excepción.
    - `offer(element)` -> agrega un elemento al final de la cola. Si la cola está llena, devuelve falso
    - `remove()` -> elimina y devuelve el elemento al principio de la cola. Si la cola está vacía, genera una excepción
    - `poll()` -> elimina y devuelve el elemento al principio de la cola. Si la cola está vacía, devuelve nulo.
    - `element()` -> Devuelve el elemento al principio de la cola sin eliminarlo. Si la cola está vacía, genera una excepción.
    - `peek()` -> Devuelve el elemento al principio de la cola sin eliminarlo. Si la cola está vacía, devuelve nulo.

-----------------------------------
# Interfaz Deque
La interfaz Deque presente en el paquete java.util es un subtipo de la interfaz `Queue`

> Los Deques soportan la inserción y extracción del elemento por ambos extremos. 

Se puede utilizar como cola (primero en entrar, primero en salir/FIFO) o como pila (último en entrar, primero en salir/LIFO)

### Ventajas de utilizar Deque
1. **De doble extremo:** La principal ventaja de la interfaz Deque es que proporciona una cola de doble extremo, que permite agregar y eliminar elementos de ambos extremos de la cola 
2. **Flexibilidad:** La interfaz Deque proporciona una serie de métodos para agregar, eliminar y recuperar elementos de ambos extremos de la cola, lo que le brinda una gran flexibilidad en su uso.
3. **Operaciones de bloqueo**: La interfaz Deque proporciona métodos de bloqueo, como `takeFirst` y `takeLast`, que le permiten esperar a que los elementos estén disponibles o que haya espacio disponible en la cola.

### Desventajas de usar Deque
1. **Rendimiento**: el rendimiento de un Deque puede ser más lento que el de otras estructuras de datos, como una lista vinculada o una matriz, porque proporciona más funcionalidad.
2. **Dependiente de la implementación:** el comportamiento de un Deque puede depender de la implementación que utilice. Por ejemplo, algunas implementaciones pueden proporcionar operaciones seguras para subprocesos, mientras que otras no.

# Interfaz PriorityQueue
Se utiliza PriorityQueue cuando se supone que los objetos deben procesarse según la prioridad.
Los elementos de la cola de prioridad se ordenan según el orden natural o mediante un comparador proporcionado en el momento de la construcción de la cola, según el constructor que se utilice.

> La clase implementa las interfaces `Serializable` , `Iterable<E>` , `Collection<E>` , `Queue<E>` .

### Puntos importantes
- PriorityQueue no permite valores nulos.
- No podemos crear una PriorityQueue de objetos que no sean comparables. (Requiere que los objetos que almacena sean comparables, ya que necesita ordenarlos internamente según un criterio de prioridad)
- PriorityQueue son colas independientes (Cada instancia de PriorityQueue es independiente de las demás.).
- Si varios elementos tienen el mismo valor más bajo, uno de ellos se seleccionará de forma arbitraria para ser la cabeza.

- Dado que PriorityQueue no es seguro para subprocesos, Java proporciona la clase `PriorityBlockingQueue`
- Hereda métodos de las clases `AbstractQueue` , `AbstractCollection`` , `Collection` y `Object`.


`PriorityQueue()`: Crea una PriorityQueue con la capacidad inicial predeterminada (11) que ordena sus elementos según su orden natural.
```java
PriorityQueue<E> pq = nueva PriorityQueue<E>();
```

# Virtual Threads

> Los virtual threads (hilos virtuales) son una nueva característica de Java que aborda las limitaciones en el modelo de concurrencia tradicional de Java.

Los Virtual Threads son una característica introducida en Java 21 como parte del Project Loom. Son hilos gestionados por la JVM y no por el sistema operativo, lo que permite crear y manejar millones de hilos de forma eficiente.

## Comparación con Threads Tradicionales

- **Threads Tradicionales:** Gestionados por el sistema operativo, costosos en términos de recursos, limitados en número.
- **Virtual Threads:** Hilos livianos gestionados por la JVM, permitiendo una concurrencia masiva con bajo consumo de recursos.

## Ventajas de Virtual Threads
- **Escalabilidad:** Permiten manejar millones de hilos simultáneamente, ideales para aplicaciones con alta concurrencia.
- **Simplicidad:** Facilitan la programación concurrente, eliminando la necesidad de pools de hilos.
- **Compatibilidad:** Funcionan con las APIs estándar de Java y se integran fácilmente en el código existente.

## Desventajas de Virtual Threads
- **Tareas CPU-bound:** No son ideales para tareas que consumen intensamente la CPU, donde no ofrecen beneficios significativos sobre los hilos tradicionales.
- **Nuevas Prácticas:** Requieren considerar nuevas prácticas de desarrollo y un cambio en la mentalidad de programación.

## Características de Virtual Threads

- **Creación y Manejo:** Se pueden crear fácilmente usando métodos como Thread.startVirtualThread y Thread.ofVirtual.
- **Sin Afinidad de Procesador:** No mantienen afinidad con hilos específicos del sistema operativo.
- **Daemon Threads:** Siempre se ejecutan como hilos daemon.
- **Prioridad Fija:** No se puede cambiar su prioridad.

## Cómo usar threads virtuales
La clase `Thread` proporciona algunos métodos para construir con ellos instancias de un `VirtualThread`. Por ejemplo: `startVirtualThread`, crea el virtual thread y lo inicia, todo en una misma operación.
```java
Runnable task = () -> System.out.println("Hello World!");

// Creating and starting the thread in the same operation
Thread.startVirtualThread(task);
```

También usando el método `ofVirtual()` que devuelve un `Builder` para crear paso a paso el hilo deseado.
```java

//Creating the Virtual thread, and then Running the start method. 
var thread = Thread.ofVirtual().start(task);
var thread2 = Thread.ofVirtual().name("My Thread").start(task);
```

o podemos crear un virtual thread pero sin iniciarlo
```java
var unstartedThread = Thread.ofVirtual().unstarted();
//... some other logic... 
unstartedThread.started(); //Now starts the thread
```
## Executor Service y Virtual Threads
Un pool de threads es una estrategia válida para reutilizar los threads de plataforma costosos para múltiples tareas, pero con los threads virtuales, que son livianos y económicos, no es necesario crear un grupo de ellos.
**ExecutorService** es una API que proporciona algunos grupos de subprocesos en Java y se usa ampliamente en muchas aplicaciones.

Si se quiere aprovechar los beneficios de los threads virtuales pero sin refactorizar el código existente mediante ExecutorService, puede utilizar la implementación VirtualThreadPerTaskExecutor. Como su nombre lo indica, crea un Executor que crea thread virtuales por Tarea, en otras palabras, no está reutilizando o “agrupando” los hilos virtuales.

```java
Runnable task = () -> System.out.println("Hello, world");
ExecutorService executorService = Executors.newVirtualThreadPerTaskExecutor();
executorService.execute(task);
```

## Conclusión
La eliminación de la participación del sistema operativo en el ciclo de vida de un subproceso virtual es lo que elimina el cuello de botella de escalabilidad. Con esto, hay una reducción drástica de los requisitos de recursos para manejar múltiples procesos en competencia, dando como resultado un mayor rendimiento.

# Java 21 Sequenced Collections

**Desde Java 21,** "**Sequenced Collections**" **es una nueva característica añadida a las clases/interfaces Collection existentes que les permite acceder al primer y al último elemento de la misma utilizando los nuevos métodos por defecto.** La característica también nos permite obtener una vista invertida de la colección con una simple llamada a un método.

Hay que tener en cuenta que el orden de encuentro no implica la posición física de los elementos. Sólo significa que un elemento está antes (más cerca del primer elemento) o después (más cerca del último elemento) del otro elemento.

Profundicemos en esta nueva característica añadida desde Java 21.

## 1. Qué son las Sequenced Collections?

Esta nueva iniciativa [[JEP-431](https://openjdk.org/jeps/431)] introduce 3 nuevas interfaces en la jerarquía de colecciones que permiten que las clases de colecciones existentes tengan un orden de encuentro definido. El orden tendrá un primer elemento bien definido, el segundo elemento, y así sucesivamente, hasta el último elemento.

Estas nuevas interfaces son:

- _**[SequencedCollection](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/SequencedCollection.html)**_
- **_[SequencedSet](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/SequencedSet.html)_**
- _**[SequencedMap](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/SequencedMap.html)**_

![](https://cr.openjdk.org/~smarks/collections/SequencedCollectionDiagram20220216.png)

## 2. Motivación detrás de _Sequenced Collections_

La motivación para introducir las interfaces secuenciadas es una larga demanda pendiente de métodos sencillos para obtener el primer y el último elemento de una colección. Actualmente, antes de Java 21, si queremos obtener el primer y el último elemento de una _ArrayList_ codificaríamos:

*Not a Clean Code*

```java
var firstItem = arrayList.iterator().next(); 
var lastItem = arrayList.get(arrayList.size() - 1);
```

**Con las nuevas Sequenced Collections, podemos obtener el primer y el último elemento utilizando métodos más sencillos:**

*This is Clean*

```java
var firstItem = arrayList.getFirst();
var lastItem = arrayList.getLast();
```

## 3. La interfaz _SequencedCollection_ 

La interfaz **_SequencedCollection_ proporciona métodos para añadir, recuperar y eliminar elementos en cualquiera de los extremos de la colección**, junto con el método _reversed()_, que proporciona una vista con orden inverso de esta colección.

Como podemos ver todos los métodos, excepto _reversed()_, son métodos por defecto y proporcionan una implementación por defecto.

*SequencedCollection.java*

```java
interface SequencedCollection<E> extends Collection<E> {

  // New Method

  SequencedCollection<E> reversed();

  // Promoted methods from Deque<E>

  void addFirst(E);
  void addLast(E);

  E getFirst();
  E getLast();

  E removeFirst();
  E removeLast();
}
```

Por ejemplo, el siguiente programa crea una _ArrayList_ y realiza nuevas operaciones secuenciadas en esta lista.

```java
ArrayList<Integer> arrayList = new ArrayList<>();

arrayList.add(1);   // List contains: [1]

arrayList.addFirst(0);  // List contains: [0, 1]
arrayList.addLast(2);   // List contains: [0, 1, 2]

Integer firstElement = arrayList.getFirst();  // 0
Integer lastElement = arrayList.getLast();  // 2

List<Integer> reversed = arrayList.reversed();  
System.out.println(reversed); // Prints [2, 1, 0]
```

Tenga en cuenta que cualquier modificación de la lista es visible en los métodos, incluida la vista inversa.

```java
// previous code ...

arrayList.add(3);

System.out.println( arrayList );	  //[0, 1, 2, 3]
System.out.println( arrayList.reversed() );	//[3, 2, 1, 0]
```

## 4. La interfaz _SequencedSet_ 

La interfaz _SequencedSet_ es específica de las implementaciones de _Set_ como _LinkedHashSet_. **_SequencedSet_ hereda _SequencedCollection_** y sobreescribe su método _reversed()_ y la única diferencia es que el tipo de retorno de _SequencedSet.reversed()_ es _SequencedSet_.

*SequencedSet.java*

```java
interface SequencedSet<E> extends SequencedCollection<E>, Set<E> {

    SequencedSet<E> reversed();
}
```

Veamos un ejemplo de utilización de estos métodos en sets.

```java
LinkedHashSet<Integer> linkedHashSet = new LinkedHashSet<>(List.of(1, 2, 3));

Integer firstElement = linkedHashSet.getFirst();   // 1
Integer lastElement = linkedHashSet.getLast();    // 3

linkedHashSet.addFirst(0);  //List contains: [0, 1, 2, 3]
linkedHashSet.addLast(4);   //List contains: [0, 1, 2, 3, 4]

System.out.println(linkedHashSet.reversed());   //Prints [5, 3, 2, 1, 0]
```

## 5. La interfaz _SequencedMap_

El _SequencedMap_ es específico de las clases _Map_, como _LinkedHashMap_. No implementa la _SequencedCollection_ y proporciona sus propios métodos que aplican el orden de acceso a las entradas del mapa en lugar de elementos individuales.

*SequencedMap.java*

```java
interface SequencedMap<K,V> extends Map<K,V> {

  // New Methods

  SequencedMap<K,V> reversed();

  SequencedSet<K> sequencedKeySet();
  SequencedCollection<V> sequencedValues();
  SequencedSet<Entry<K,V>> sequencedEntrySet();

  V putFirst(K, V);
  V putLast(K, V);

  // Promoted Methods from NavigableMap<K, V>
  
  Entry<K, V> firstEntry();
  Entry<K, V> lastEntry();
  
  Entry<K, V> pollFirstEntry();
  Entry<K, V> pollLastEntry();
}
```

Las colecciones de vistas proporcionadas por los métodos _keySet()_, _values()_, _entrySet()_, _sequencedKeySet()_, _sequencedValues()_ y _sequencedEntrySet()_ reflejan el mismo orden de encuentro de los elementos. La diferencia es que los valores de retorno de los métodos _sequencedKeySet()_, _sequencedValues()_ y _sequencedEntrySet()_ son tipos secuenciados.

```java
LinkedHashMap<Integer, String> map = new LinkedHashMap<>();

map.put(1, "One");
map.put(2, "Two");
map.put(3, "Three");

map.firstEntry();   //1=One
map.lastEntry();    //3=Three

System.out.println(map);  //{1=One, 2=Two, 3=Three}

Map.Entry<Integer, String> first = map.pollFirstEntry();   //1=One
Map.Entry<Integer, String> last = map.pollLastEntry();    //3=Three

System.out.println(map);  //{2=Two}

map.putFirst(1, "One");     //{1=One, 2=Two}
map.putLast(3, "Three");    //{1=One, 2=Two, 3=Three}

System.out.println(map);  //{1=One, 2=Two, 3=Three}
System.out.println(map.reversed());   //{3=Three, 2=Two, 1=One}
```

## 6. Nuevos métodos en la clase _Collections_ 

La clase Collections es una clase de utilidad que contiene métodos para operaciones comunes sobre tipos de colecciones. Una de estas operaciones es convertir una colección mutable en una inmutable.

Por ejemplo, el método _Collections.unmodifiableList()_ devuelve una vista no modificable de la lista especificada. Siguiendo con el mismo tema, la clase _Collections_ tiene ahora tres nuevos métodos que devuelven vistas inmutables para los nuevos tipos añadidos.

```java
Collections.unmodifiableSequencedCollection(sequencedCollection);
Collections.unmodifiableSequencedSet(sequencedSet);
Collections.unmodifiableSequencedMap(sequencedMap);
```

## 7. Precauciones con _UnsupportedOperationException_

Las nuevas interfaces también afectan a los tipos de colección no modificables. Si intentamos utilizar las nuevas operaciones _add_ o _remove_ en una colección no modificable, nos encontraremos con la _UnsupportedOperationException_.

En el siguiente ejemplo, _List_ es un tipo _no modificable_ por lo que no podemos utilizar métodos como _addFirst()_, _addLast()_ etc.

```java
List<Integer> list = List.of(1, 2, 3);

//list.addLast(4);  //Exception in thread "main" java.lang.UnsupportedOperationException
```

Del mismo modo, algunas colecciones ya tienen un orden de clasificación definido, y por lo tanto los métodos que fuerzan los órdenes (por ejemplo _addFirst()_, _addLast()_ etc) no tienen sentido, invocar estos métodos lanzará _UnsupportedOperationException_.

```java
TreeSet<Integer> set = new TreeSet(List.of(1, 2, 3));

// set.addFirst(4);  //Exception in thread "main" java.lang.UnsupportedOperationException
```

## 8. _NoSuchElementException_ en Collections vacías

Si intentamos utilizar los métodos secuenciados en una colección vacía, obtendremos la _NoSuchElementException_, porque no hay ningún elemento presente para devolver desde el método.

```java
List<Integer> list = List.of();

//list.getFirst();  //Exception in thread "main" java.lang.NoSuchElementException
```

## 9. Pitfalls

Los cambios en las Sequenced Collections se han integrado bien en el marco de trabajo de colecciones, y el código que simplemente utiliza implementaciones de colecciones no se verá afectado en gran medida. Aún así, si nuestras clases implementan otras interfaces _Collection_ para crear tipos personalizados, pueden surgir algunas incompatibilidades.

Por ejemplo, si las implementaciones personalizadas existentes utilizan los métodos con el mismo nombre, surgirá un conflicto de nombres y es posible que tenga que refactorizar el código al actualizar a Java 21.

Del mismo modo, la interfaz _List_ y _Deque_ proporcionan anulaciones covariantes del método _reversed()_. El primer método devuelve _List_ y el otro devuelve _Deque_.

Así que si la clase personalizada implementa ambas interfaces, _List_ y _Deque_, entonces empezará a fallar a partir de Java 21.

```java
class MyList implements List<T>, Deque<T> {	// This will fail in Java 21
	
	//...
}
```

La solución para corregir este error es definir un nuevo método `reversed()` en la clase MyList y devolver un tipo que sea subtipo de _List_ así como de _Deque_. En nuestro caso, _MyList_ implementa ambas interfaces por lo que podemos devolverlo desde el método _reversed()_.

```java
class MyList implements List<T>, Deque<T> {	// This will work
	
	//...

	MyList<E> reversed() {
		// implement the reversed method
	}
}
```


## 10. Conclusión

La Sequenced Collection es una gran adición para hacer el lenguaje Java más adaptable y fácil de usar para los nuevos desarrolladores. La mayoría de las colecciones Java ya tenían un orden de encuentro definido a través de iteradores, las nuevas interfaces lo hacen más oficial y proporcionan métodos de uso directo para que sea aún más fácil interactuar con los elementos de ambos extremos de una colección.

