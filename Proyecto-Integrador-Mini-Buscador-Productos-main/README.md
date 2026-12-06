# Mini-Buscador de Productos con Duelo de Búsquedas en Java

Proyecto Integrador en Clase (Cierre de Curso) — Estructura de Datos (AED-1026),
Unidad 6. Aplicación de Tablas Hash con Exploración Lineal, comparando su
velocidad real frente a la Búsqueda Secuencial y la Búsqueda Binaria.

> **Regla principal del maestro:** se trabaja con arreglos tradicionales
> (`Producto[]`) y Exploración Lineal. Está prohibido usar `HashMap`,
> `Hashtable` o librerías de búsqueda integradas.

## Archivos

| Archivo | Estado |
| --- | --- |
| `Producto.java` | Completo (código base, sin cambios) |
| `TablaHash.java` | Completado: TODO 1, 2 y 3 |
| `Main.java` | Completado: TODO 4, 5 y 6 (6a y 6b) |
| `README.md` | Este archivo |

## Qué se completó (líneas cambiadas)

### TablaHash.java

- **TODO 1 — `funcionHash`, líneas 17-20.** Se reemplazó `return 0;` por la
  fórmula del módulo:
  ```java
  return Math.abs(codigo) % TAM;
  ```
  `Math.abs` evita un índice negativo cuando el código es negativo, porque
  en Java el operador `%` conserva el signo del dividendo.

- **TODO 2 — `insertar`, líneas 28-35.** Exploración Lineal:
  ```java
  int indice = funcionHash(p.getCodigo());
  while (tabla[indice] != null) {
      totalColisiones++;
      indice = (indice + 1) % TAM;
  }
  tabla[indice] = p;
  totalElementos++;
  ```
  Cada vez que la casilla inicial está ocupada se cuenta una colisión y se
  avanza circularmente con `(indice + 1) % TAM`, hasta el primer espacio
  vacío. El guarda `if (totalElementos >= TAM)` del código base evita
  insertar en una tabla llena.

- **TODO 3 — `buscar`, líneas 38-50.** Búsqueda con Exploración Lineal:
  ```java
  int indice = funcionHash(codigo);
  int intentos = 0;
  while (tabla[indice] != null && intentos < TAM) {
      if (tabla[indice].getCodigo() == codigo) {
          return tabla[indice];
      }
      indice = (indice + 1) % TAM;
      intentos++;
  }
  return null;
  ```
  Se recorre desde el índice inicial mientras la casilla no sea `null`. El
  contador `intentos < TAM` impide un ciclo infinito si la tabla está llena
  o el código no existe. Si se topa con un `null`, el código no está: se
  retorna `null`.

### Main.java

- **TODO 4 — `busquedaSecuencial`, líneas 119-129.** Recorre el arreglo de
  inicio a fin con un `for` y retorna `arr[i]` cuando
  `arr[i].getCodigo() == codigo`; si termina el ciclo, retorna `null`.

- **TODO 5 — `busquedaBinaria`, líneas 131-148.** Búsqueda binaria sobre el
  arreglo ordenado, con `inicio = 0`, `fin = arr.length - 1` y
  `medio = (inicio + fin) / 2`. Si `arr[medio]` es menor que el código se
  busca a la derecha (`inicio = medio + 1`); si es mayor, a la izquierda
  (`fin = medio - 1`). Si los límites se cruzan, retorna `null`.

- **TODO 6a — Duelo, Búsqueda Binaria, líneas 71-77.** Medición con
  `System.nanoTime()`, igual que el ejemplo de la secuencial:
  ```java
  long inicioBin = System.nanoTime();
  Producto resBin = busquedaBinaria(arregloProductos, buscarCod);
  long finBin = System.nanoTime();
  long tiempoBin = finBin - inicioBin;
  ```

- **TODO 6b — Duelo, Tabla Hash, líneas 79-85.** Igual que la anterior,
  llamando a `tablaHash.buscar(buscarCod)`:
  ```java
  long inicioHash = System.nanoTime();
  Producto resHash = tablaHash.buscar(buscarCod);
  long finHash = System.nanoTime();
  long tiempoHash = finHash - inicioHash;
  ```

`Producto.java` no se modificó: es el código base completo (código, nombre,
precio, getters y `toString`).

## Cómo compilar y correr

### En IntelliJ IDEA

1. Crea un proyecto Java y copia los tres archivos `.java` en el mismo
   paquete (el código base no declara `package`, así que van en la raíz
   del `src`).
2. Ejecuta `Main.java`.
3. En el menú, elige primero la **opción 1** para cargar los 10,000
   productos, luego la **opción 3** para el duelo y la **opción 4** para
   ver las estadísticas de la Tabla Hash.

### En terminal

```bash
javac Producto.java TablaHash.java Main.java
java Main
```

## Cómo se generan los datos

La opción 1 genera 10,000 productos con códigos siempre crecientes
(ordenados, para que la binaria funcione), con saltos variables de 1 a 5
para provocar colisiones reales en la Tabla Hash:

```java
codigoGenerado += (i % 5) + 1;
Producto p = new Producto(codigoGenerado, "Producto #" + (i + 1), 15.0 + (i * 0.25));
```

- Primeros códigos: 1, 3, 6, 10, 15, 16, 18, 21, 25, 30, ...
- Último código generado: **30000** (el código 30000 sí existe; es el
  último producto).
- El código **99999 no existe**, por lo que sirve para probar la búsqueda
  de un producto ausente en los tres métodos.

## Resultados esperados (verificados por simulación)

Con `TAM = 15013` y 10,000 productos (`α = 10000 / 15013 ≈ 0.666`):

- Productos guardados: 10,000; casillas libres: 5,013.
- Colisiones al insertar: **999** (9,001 productos cayeron en su índice
  inicial y 999 se desplazaron exactamente 1 casilla; el primer
  desplazado es el código 15016, con `h = 3`).
- Búsqueda del código **30000**: secuencial 10,000 comparaciones,
  binaria 14 comparaciones, hash 1 sonda (índice inicial 14987).
- Búsqueda del código **99999** (no existe): secuencial 10,000
  comparaciones, binaria 14 comparaciones, hash 1 casilla ocupada
  revisada y luego un `null` (índice inicial 9921).

Los tiempos en nanosegundos varían en cada equipo y en cada corrida, por
eso el reporte los toma de la captura de consola real; lo que no cambia es
el orden: la secuencial es la más lenta con el último código, la binaria
es rápida y la hash es directa.

## Defensa en vivo: cambiar TAM de 15013 a 10007

En `TablaHash.java`, línea 6, cambia:

```java
private final int TAM = 15013;
```

por:

```java
private final int TAM = 10007;
```

Con 10,000 productos el factor de carga sube de `α ≈ 0.666` a
`α ≈ 0.999` y solo quedan **7 casillas libres** (en vez de 5,013).
Verificado por simulación, las colisiones al insertar suben de **999 a
9,982** (casi 10 veces), el desplazamiento máximo pasa de 1 a 6 casillas
y el promedio de sondas en una búsqueda exitosa pasa de 1.10 a 2.00.
La búsqueda de un código ausente como el 99999 pasa de revisar 1 casilla
ocupada a revisar **51 casillas ocupadas** antes de topar con un `null`.
Por eso el duelo se degrada: el `while` de la exploración lineal tiene
que caminar conglomerados cada vez más largos.

## Autor

- **Victor Ruiz Ruiz** 
- **Vann Lucca Mata Hernandez**  
- **Marco Anonio Pavia Flores** 
- Instituto Tecnológico Superior de Xalapa
- Ingeniería en Sistemas Computacionales
- Estructura de Datos (AED-1026)
- Docente: Víctor Hugo Vásquez Herrera
