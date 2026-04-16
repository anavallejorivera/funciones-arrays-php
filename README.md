# 🗂️ Funciones de Arrays en PHP — Guía Completa

> Referencia exhaustiva de todas las funciones de arrays disponibles en PHP, con descripciones detalladas, parámetros, valores de retorno y ejemplos prácticos.

---

## 📋 Tabla de Contenidos

1. [Creación e Inicialización](#1-creación-e-inicialización)
2. [Añadir y Eliminar Elementos](#2-añadir-y-eliminar-elementos)
3. [Búsqueda y Verificación](#3-búsqueda-y-verificación)
4. [Ordenación](#4-ordenación)
5. [Combinación y Fusión](#5-combinación-y-fusión)
6. [Comparación de Arrays](#6-comparación-de-arrays)
7. [Transformación y Procesamiento](#7-transformación-y-procesamiento)
8. [Extracción de Claves y Valores](#8-extracción-de-claves-y-valores)
9. [División y Segmentación](#9-división-y-segmentación)
10. [Operaciones Matemáticas](#10-operaciones-matemáticas)
11. [Aleatorización](#11-aleatorización)
12. [Navegación Interna (Puntero)](#12-navegación-interna-puntero)
13. [Conversión y Serialización](#13-conversión-y-serialización)
14. [Funciones Misceláneas](#14-funciones-misceláneas)
15. [🧠 Mapa Mental](#-mapa-mental)

---

## 1. Creación e Inicialización

### `array()`
Crea un array. Es la función más básica y fundamental.

```php
// Array indexado
$frutas = array("manzana", "pera", "naranja");

// Sintaxis corta (PHP 5.4+)
$frutas = ["manzana", "pera", "naranja"];

// Array asociativo
$persona = array("nombre" => "Ana", "edad" => 30, "ciudad" => "Zaragoza");

// Array multidimensional
$matriz = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
];
```

---

### `array_fill(int $start_index, int $count, mixed $value): array`
Rellena un array con un valor determinado.

| Parámetro | Descripción |
|-----------|-------------|
| `$start_index` | Índice inicial del array |
| `$count` | Número de elementos a insertar |
| `$value` | Valor con el que rellenar |

```php
$ceros    = array_fill(0, 5, 0);
// [0, 0, 0, 0, 0]

$negativo = array_fill(-3, 5, "PHP");
// [-3 => "PHP", -2 => "PHP", -1 => "PHP", 0 => "PHP", 1 => "PHP"]
```

---

### `array_fill_keys(array $keys, mixed $value): array`
Crea un array usando claves predefinidas y un valor común.

```php
$claves    = ["nombre", "email", "telefono"];
$formulario = array_fill_keys($claves, "");
// ["nombre" => "", "email" => "", "telefono" => ""]

// Útil para inicializar estructuras
$contadores = array_fill_keys(["lunes", "martes", "miercoles"], 0);
// ["lunes" => 0, "martes" => 0, "miercoles" => 0]
```

---

### `range(mixed $start, mixed $end, int|float $step = 1): array`
Crea un array con un rango de valores.

```php
$numeros  = range(1, 10);
// [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

$pares    = range(0, 20, 2);
// [0, 2, 4, 6, 8, 10, 12, 14, 16, 18, 20]

$letras   = range('a', 'z');
// ['a', 'b', 'c', ..., 'z']

$inverso  = range(10, 1);
// [10, 9, 8, ..., 1]

$decimales = range(0, 1, 0.25);
// [0, 0.25, 0.5, 0.75, 1.0]
```

---

### `compact(array|string ...$var_names): array`
Crea un array a partir de variables del contexto actual.

```php
$nombre = "Ana";
$edad   = 30;
$ciudad = "Zaragoza";

$persona = compact("nombre", "edad", "ciudad");
// ["nombre" => "Ana", "edad" => 30, "ciudad" => "Zaragoza"]
```

---

### `extract(array &$array, int $flags = EXTR_OVERWRITE, string $prefix = ""): int`
Importa variables desde un array al ámbito actual (inverso de `compact`).

```php
$datos = ["nombre" => "María", "edad" => 25, "pais" => "España"];
extract($datos);

echo $nombre; // María
echo $edad;   // 25
echo $pais;   // España

// Con prefijo para evitar colisiones
extract($datos, EXTR_PREFIX_ALL, "usr");
echo $usr_nombre; // María
```

---

## 2. Añadir y Eliminar Elementos

### `array_push(array &$array, mixed ...$values): int`
Añade uno o más elementos al **final** del array. Retorna el nuevo número de elementos.

```php
$stack = ["a", "b"];
array_push($stack, "c", "d");
// $stack = ["a", "b", "c", "d"]

// Equivalente más eficiente para un solo elemento:
$stack[] = "e";
```

---

### `array_pop(array &$array): mixed`
Extrae y **retorna** el último elemento del array (modifica el array original).

```php
$stack = ["manzana", "pera", "naranja"];
$ultimo = array_pop($stack);
// $ultimo = "naranja"
// $stack  = ["manzana", "pera"]
```

---

### `array_shift(array &$array): mixed`
Extrae y retorna el **primer** elemento, reindexando el array.

```php
$cola = ["primero", "segundo", "tercero"];
$extraido = array_shift($cola);
// $extraido = "primero"
// $cola     = ["segundo", "tercero"] (índices reajustados a 0, 1)
```

---

### `array_unshift(array &$array, mixed ...$values): int`
Añade uno o más elementos al **inicio** del array. Reindexará las claves numéricas.

```php
$numeros = [3, 4, 5];
array_unshift($numeros, 1, 2);
// $numeros = [1, 2, 3, 4, 5]
```

---

### `array_splice(array &$array, int $offset, ?int $length = null, mixed $replacement = []): array`
Elimina y/o reemplaza una porción del array. Retorna los elementos eliminados.

| Parámetro | Descripción |
|-----------|-------------|
| `$offset` | Posición de inicio (negativo = desde el final) |
| `$length` | Cantidad de elementos a eliminar |
| `$replacement` | Elementos a insertar en su lugar |

```php
$letras = ["a", "b", "c", "d", "e"];

// Eliminar 2 elementos desde posición 1
$eliminados = array_splice($letras, 1, 2);
// $eliminados = ["b", "c"]
// $letras     = ["a", "d", "e"]

// Reemplazar elementos
$colores = ["rojo", "verde", "azul"];
array_splice($colores, 1, 1, ["amarillo", "naranja"]);
// $colores = ["rojo", "amarillo", "naranja", "azul"]

// Insertar sin eliminar
$nums = [1, 2, 5, 6];
array_splice($nums, 2, 0, [3, 4]);
// $nums = [1, 2, 3, 4, 5, 6]
```

---

## 3. Búsqueda y Verificación

### `in_array(mixed $needle, array $haystack, bool $strict = false): bool`
Comprueba si un valor existe en un array.

```php
$frutas = ["manzana", "pera", "naranja"];

var_dump(in_array("pera", $frutas));       // bool(true)
var_dump(in_array("uva", $frutas));        // bool(false)

// Modo estricto (compara también el tipo)
$mixed = [1, "2", 3, true];
var_dump(in_array("1", $mixed));           // bool(true)  — sin strict
var_dump(in_array("1", $mixed, true));     // bool(false) — con strict, "1" !== 1
```

---

### `array_search(mixed $needle, array $haystack, bool $strict = false): int|string|false`
Busca un valor y retorna su **clave** (o `false` si no se encuentra).

```php
$paises = ["ES" => "España", "FR" => "Francia", "DE" => "Alemania"];
$clave = array_search("Francia", $paises);
// $clave = "FR"

$posicion = array_search(3, [1, 2, 3, 4, 5]);
// $posicion = 2

// Si no existe
$resultado = array_search("Italia", $paises);
// $resultado = false
```

---

### `array_key_exists(string|int $key, array $array): bool`
Verifica si una clave existe en el array (también detecta claves con valor `null`).

```php
$config = ["debug" => true, "version" => null, "host" => "localhost"];

var_dump(array_key_exists("version", $config));  // bool(true)  ← detecta null
var_dump(isset($config["version"]));              // bool(false) ← no detecta null
var_dump(array_key_exists("puerto", $config));   // bool(false)
```

---

### `array_key_first(array $array): int|string|null`
Retorna la **primera clave** del array sin modificarlo (PHP 7.3+).

```php
$datos = ["ciudad" => "Zaragoza", "pais" => "España", "cp" => 50001];
$primera = array_key_first($datos);
// $primera = "ciudad"
```

---

### `array_key_last(array $array): int|string|null`
Retorna la **última clave** del array sin modificarlo (PHP 7.3+).

```php
$datos = ["ciudad" => "Zaragoza", "pais" => "España", "cp" => 50001];
$ultima = array_key_last($datos);
// $ultima = "cp"
```

---

## 4. Ordenación

> ⚠️ Todas las funciones de ordenación modifican el array **original** (por referencia).

### `sort(array &$array, int $flags = SORT_REGULAR): bool`
Ordena por **valores** en orden **ascendente**, reindexando las claves numéricas.

```php
$numeros = [3, 1, 4, 1, 5, 9, 2, 6];
sort($numeros);
// [1, 1, 2, 3, 4, 5, 6, 9]

$palabras = ["banana", "Manzana", "cereza"];
sort($palabras, SORT_STRING | SORT_FLAG_CASE);
// ["banana", "cereza", "Manzana"]
```

---

### `rsort(array &$array, int $flags = SORT_REGULAR): bool`
Ordena por valores en orden **descendente**.

```php
$numeros = [3, 1, 4, 1, 5, 9];
rsort($numeros);
// [9, 5, 4, 3, 1, 1]
```

---

### `asort(array &$array, int $flags = SORT_REGULAR): bool`
Ordena por valores ascendente **conservando las claves asociativas**.

```php
$edades = ["Ana" => 30, "Luis" => 25, "Maria" => 28];
asort($edades);
// ["Luis" => 25, "Maria" => 28, "Ana" => 30]
```

---

### `arsort(array &$array, int $flags = SORT_REGULAR): bool`
Ordena por valores descendente **conservando las claves**.

```php
$puntuaciones = ["jugador1" => 80, "jugador2" => 95, "jugador3" => 70];
arsort($puntuaciones);
// ["jugador2" => 95, "jugador1" => 80, "jugador3" => 70]
```

---

### `ksort(array &$array, int $flags = SORT_REGULAR): bool`
Ordena por **claves** en orden ascendente.

```php
$meses = [3 => "marzo", 1 => "enero", 2 => "febrero"];
ksort($meses);
// [1 => "enero", 2 => "febrero", 3 => "marzo"]
```

---

### `krsort(array &$array, int $flags = SORT_REGULAR): bool`
Ordena por claves en orden **descendente**.

```php
$config = ["z_timeout" => 30, "a_host" => "localhost", "m_port" => 3306];
krsort($config);
// ["z_timeout" => 30, "m_port" => 3306, "a_host" => "localhost"]
```

---

### `usort(array &$array, callable $callback): bool`
Ordena por valores usando una **función de comparación personalizada**.

```php
$personas = [
    ["nombre" => "Carlos", "edad" => 35],
    ["nombre" => "Ana",    "edad" => 28],
    ["nombre" => "Luis",   "edad" => 42],
];

usort($personas, fn($a, $b) => $a["edad"] <=> $b["edad"]);
// Ordenado: Ana(28), Carlos(35), Luis(42)

// Ordenar por longitud de nombre
$nombres = ["Alejandro", "Ana", "Beatriz", "Jo"];
usort($nombres, fn($a, $b) => strlen($a) <=> strlen($b));
// ["Jo", "Ana", "Beatriz", "Alejandro"]
```

---

### `uasort(array &$array, callable $callback): bool`
Igual que `usort` pero **conserva las claves**.

```php
$productos = [
    "mesa"  => ["precio" => 150, "stock" => 5],
    "silla" => ["precio" => 75,  "stock" => 12],
    "sofa"  => ["precio" => 500, "stock" => 2],
];

uasort($productos, fn($a, $b) => $a["precio"] <=> $b["precio"]);
// silla(75), mesa(150), sofa(500) — con claves intactas
```

---

### `uksort(array &$array, callable $callback): bool`
Ordena por **claves** con función personalizada.

```php
$datos = ["banana" => 2, "apple" => 5, "cherry" => 1];
uksort($datos, fn($a, $b) => strcmp($a, $b));
// ["apple" => 5, "banana" => 2, "cherry" => 1]
```

---

### `natsort(array &$array): bool`
Ordenación **natural** (compara strings como lo haría un humano).

```php
$archivos = ["archivo10.txt", "archivo2.txt", "archivo1.txt", "archivo20.txt"];
natsort($archivos);
// archivo1.txt, archivo2.txt, archivo10.txt, archivo20.txt

// Sin natsort (con sort estándar):
sort($archivos);
// archivo1.txt, archivo10.txt, archivo2.txt, archivo20.txt ← incorrecto
```

---

### `natcasesort(array &$array): bool`
Igual que `natsort` pero **insensible a mayúsculas**.

```php
$items = ["IMG10.png", "img2.PNG", "IMG1.jpg"];
natcasesort($items);
// img1.jpg, img2.PNG, IMG10.png
```

---

### `array_multisort(array &$array, mixed ...$rest): bool`
Ordena múltiples arrays o arrays multidimensionales.

```php
$nombres    = ["Carlos", "Ana",   "Luis",  "Beatriz"];
$edades     = [35,       28,      42,      28];

// Ordenar por edad ASC, luego por nombre ASC
array_multisort($edades, SORT_ASC, $nombres, SORT_ASC);
// Ana(28), Beatriz(28), Carlos(35), Luis(42)

// Array multidimensional
$tabla = [
    ["nombre" => "Luis",    "nota" => 7],
    ["nombre" => "Ana",     "nota" => 9],
    ["nombre" => "Carlos",  "nota" => 7],
];
$notas   = array_column($tabla, "nota");
$nombres = array_column($tabla, "nombre");
array_multisort($notas, SORT_DESC, $nombres, SORT_ASC, $tabla);
// Ana(9), Carlos(7), Luis(7)
```

---

## 5. Combinación y Fusión

### `array_merge(array ...$arrays): array`
Fusiona uno o más arrays. Las claves numéricas se reindexan; las cadenas se sobreescriben.

```php
$a = [1, 2, 3];
$b = [4, 5, 6];
$resultado = array_merge($a, $b);
// [1, 2, 3, 4, 5, 6]

$config1 = ["debug" => false, "host" => "localhost"];
$config2 = ["debug" => true,  "port" => 3306];
$merged  = array_merge($config1, $config2);
// ["debug" => true, "host" => "localhost", "port" => 3306]
```

---

### `array_merge_recursive(array ...$arrays): array`
Fusiona arrays recursivamente. En conflicto de claves, crea sub-arrays.

```php
$a = ["color" => "rojo",   "tamaño" => "M"];
$b = ["color" => "azul",   "precio" => 25];

$resultado = array_merge_recursive($a, $b);
// ["color" => ["rojo", "azul"], "tamaño" => "M", "precio" => 25]
```

---

### `array_combine(array $keys, array $values): array`
Crea un array usando un array para claves y otro para valores.

```php
$claves  = ["nombre", "edad", "ciudad"];
$valores = ["Ana", 30, "Zaragoza"];

$persona = array_combine($claves, $valores);
// ["nombre" => "Ana", "edad" => 30, "ciudad" => "Zaragoza"]

// Ejemplo práctico: procesar CSV
$encabezados = ["id", "producto", "precio"];
$fila        = ["001", "Teclado", "49.99"];
$registro    = array_combine($encabezados, $fila);
```

---

### `array_replace(array $array, array ...$replacements): array`
Reemplaza elementos del primer array con los de los siguientes.

```php
$base        = ["a" => 1, "b" => 2, "c" => 3];
$replacement = ["b" => 99, "d" => 4];

$resultado = array_replace($base, $replacement);
// ["a" => 1, "b" => 99, "c" => 3, "d" => 4]
```

---

### `array_replace_recursive(array $array, array ...$replacements): array`
Como `array_replace` pero reemplaza recursivamente en arrays anidados.

```php
$defaults = [
    "db" => ["host" => "localhost", "port" => 3306, "name" => "mydb"],
    "cache" => ["ttl" => 3600]
];
$overrides = [
    "db" => ["host" => "production.server.com", "name" => "prod_db"]
];

$config = array_replace_recursive($defaults, $overrides);
// db: host=production.server.com, port=3306, name=prod_db
// cache: ttl=3600
```

---

## 6. Comparación de Arrays

### `array_diff(array $array, array ...$arrays): array`
Retorna los valores del primer array que **no están** en los demás.

```php
$todos     = [1, 2, 3, 4, 5, 6];
$excluidos = [2, 4, 6];

$resultado = array_diff($todos, $excluidos);
// [0 => 1, 2 => 3, 4 => 5]
```

---

### `array_diff_key(array $array, array ...$arrays): array`
Como `array_diff` pero comparando por **claves**.

```php
$completo  = ["nombre" => "Ana", "edad" => 30, "password" => "secret", "email" => "ana@ejemplo.com"];
$excluir   = ["password" => ""];

$publico   = array_diff_key($completo, $excluir);
// ["nombre" => "Ana", "edad" => 30, "email" => "ana@ejemplo.com"]
```

---

### `array_diff_assoc(array $array, array ...$arrays): array`
Compara claves **y** valores. Retorna diferencias de ambos.

```php
$a = ["a" => 1, "b" => 2, "c" => 3];
$b = ["a" => 1, "b" => 9, "d" => 3];

$diff = array_diff_assoc($a, $b);
// ["b" => 2, "c" => 3]  ← "b" difiere en valor; "c" no existe en $b
```

---

### `array_intersect(array $array, array ...$arrays): array`
Retorna los valores que **sí están** en todos los arrays.

```php
$a = ["manzana", "pera", "naranja", "uva"];
$b = ["naranja", "manzana", "melón"];

$comunes = array_intersect($a, $b);
// [0 => "manzana", 2 => "naranja"]
```

---

### `array_intersect_key(array $array, array ...$arrays): array`
Como `array_intersect` pero por **claves**.

```php
$usuario   = ["nombre" => "Ana", "email" => "ana@ejemplo.com", "password" => "xxxx"];
$permitidos = ["nombre" => "", "email" => ""];

$safe = array_intersect_key($usuario, $permitidos);
// ["nombre" => "Ana", "email" => "ana@ejemplo.com"]
```

---

### `array_intersect_assoc(array $array, array ...$arrays): array`
Intersección por **clave y valor**.

```php
$a = ["a" => 1, "b" => 2, "c" => 3];
$b = ["a" => 1, "b" => 9, "c" => 3];

$interseccion = array_intersect_assoc($a, $b);
// ["a" => 1, "c" => 3]
```

---

## 7. Transformación y Procesamiento

### `array_map(callable $callback, array $array, array ...$arrays): array`
Aplica una función a cada elemento y retorna un nuevo array.

```php
// Elevar al cuadrado
$numeros  = [1, 2, 3, 4, 5];
$cuadrados = array_map(fn($n) => $n ** 2, $numeros);
// [1, 4, 9, 16, 25]

// Transformar strings
$nombres  = ["ana", "carlos", "beatriz"];
$formateados = array_map('ucfirst', $nombres);
// ["Ana", "Carlos", "Beatriz"]

// Múltiples arrays
$precios   = [10, 20, 30];
$descuentos = [0.1, 0.2, 0.15];
$finales   = array_map(fn($p, $d) => $p * (1 - $d), $precios, $descuentos);
// [9.0, 16.0, 25.5]

// Callback null → array de arrays (zip)
$a = [1, 2, 3];
$b = ["a", "b", "c"];
$zip = array_map(null, $a, $b);
// [[1, "a"], [2, "b"], [3, "c"]]
```

---

### `array_filter(array $array, ?callable $callback = null, int $mode = 0): array`
Filtra elementos por una condición. Conserva las claves.

```php
$numeros = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

// Solo pares
$pares = array_filter($numeros, fn($n) => $n % 2 === 0);
// [2 => 2, 4 => 4, 6 => 6, 8 => 8, 10 => 10]

// Sin callback: elimina valores falsy (false, null, 0, "", [])
$limpio = array_filter([0, 1, false, 2, null, 3, ""]);
// [1 => 1, 3 => 2, 5 => 3]

// Filtrar por clave (ARRAY_FILTER_USE_KEY)
$datos = ["nombre" => "Ana", "_interno" => "dato", "email" => "x@x.com"];
$publico = array_filter($datos, fn($k) => $k[0] !== "_", ARRAY_FILTER_USE_KEY);
// ["nombre" => "Ana", "email" => "x@x.com"]

// Filtrar por clave Y valor (ARRAY_FILTER_USE_BOTH)
$productos = ["mesa" => 150, "silla_rota" => 20, "sofa" => 500];
$validos   = array_filter($productos, fn($v, $k) => $v > 50 && !str_contains($k, "_"), ARRAY_FILTER_USE_BOTH);
// ["mesa" => 150, "sofa" => 500]
```

---

### `array_reduce(array $array, callable $callback, mixed $initial = null): mixed`
Reduce un array a un único valor acumulando resultados.

```php
// Suma total
$numeros = [1, 2, 3, 4, 5];
$suma    = array_reduce($numeros, fn($carry, $item) => $carry + $item, 0);
// 15

// Producto
$factorial = array_reduce(range(1, 5), fn($carry, $item) => $carry * $item, 1);
// 120

// Construir string
$palabras  = ["PHP", "es", "genial"];
$frase     = array_reduce($palabras, fn($carry, $w) => $carry . " " . $w, "");
// " PHP es genial"

// Calcular total de carrito
$carrito = [
    ["producto" => "Teclado", "precio" => 49.99, "cantidad" => 2],
    ["producto" => "Ratón",   "precio" => 25.99, "cantidad" => 1],
];
$total = array_reduce($carrito, fn($sum, $item) => $sum + ($item["precio"] * $item["cantidad"]), 0);
// 125.97
```

---

### `array_walk(array &$array, callable $callback, mixed $arg = null): bool`
Aplica una función a cada elemento **in-place** (modifica el array original).

```php
$precios = ["cafe" => 1.50, "te" => 1.20, "zumo" => 2.00];

// Añadir IVA
array_walk($precios, function(&$precio, $producto, $iva) {
    $precio = round($precio * (1 + $iva), 2);
}, 0.21);
// ["cafe" => 1.82, "te" => 1.45, "zumo" => 2.42]
```

---

### `array_walk_recursive(array &$array, callable $callback, mixed $arg = null): bool`
Como `array_walk` pero recorre arrays **anidados**.

```php
$datos = [
    "nombre" => "  Ana  ",
    "contacto" => [
        "email"  => "  ana@ejemplo.com  ",
        "ciudad" => "  Zaragoza  "
    ]
];

array_walk_recursive($datos, function(&$valor) {
    $valor = trim($valor);
});
// Todos los espacios en blanco eliminados, incluyendo niveles anidados
```

---

### `array_flip(array $array): array`
Intercambia claves y valores del array.

```php
$paises = ["ES" => "España", "FR" => "Francia", "DE" => "Alemania"];
$invertido = array_flip($paises);
// ["España" => "ES", "Francia" => "FR", "Alemania" => "DE"]

// Útil para buscar por valor rápidamente
$permisos  = ["leer", "escribir", "borrar"];
$indice    = array_flip($permisos);
// ["leer" => 0, "escribir" => 1, "borrar" => 2]
echo $indice["escribir"]; // 1
```

---

### `array_reverse(array $array, bool $preserve_keys = false): array`
Invierte el orden de los elementos.

```php
$original = [1, 2, 3, 4, 5];

$invertido          = array_reverse($original);
// [5, 4, 3, 2, 1]  — claves reindexadas: 0,1,2,3,4

$conservandoClaves  = array_reverse($original, true);
// [4 => 5, 3 => 4, 2 => 3, 1 => 2, 0 => 1]

// Arrays asociativos (siempre conservan claves)
$dias = ["lun" => 1, "mar" => 2, "mie" => 3];
array_reverse($dias);
// ["mie" => 3, "mar" => 2, "lun" => 1]
```

---

### `array_unique(array $array, int $flags = SORT_STRING): array`
Elimina valores **duplicados** conservando la primera ocurrencia y sus claves.

```php
$con_duplicados = [1, 2, 2, 3, 3, 3, 4];
$unicos         = array_unique($con_duplicados);
// [0 => 1, 1 => 2, 3 => 3, 6 => 4]

// Re-indexar después
$unicos = array_values(array_unique($con_duplicados));
// [1, 2, 3, 4]

// Con strings
$emails  = ["ana@ejemplo.com", "luis@ejemplo.com", "ana@ejemplo.com"];
$sin_dup = array_unique($emails);
// ["ana@ejemplo.com", "luis@ejemplo.com"]
```

---

### `array_pad(array $array, int $length, mixed $value): array`
Rellena el array hasta una longitud determinada.

```php
$datos   = [1, 2, 3];
$rellenado = array_pad($datos, 6, 0);
// [1, 2, 3, 0, 0, 0]

// Rellenar por la izquierda (longitud negativa)
$izquierda = array_pad($datos, -6, 0);
// [0, 0, 0, 1, 2, 3]

// Si length < count, no modifica el array
$sinCambios = array_pad($datos, 2, 0);
// [1, 2, 3]  — sin cambios
```

---

## 8. Extracción de Claves y Valores

### `array_keys(array $array, mixed $filter_value = null, bool $strict = false): array`
Retorna todas las claves (o claves de un valor específico).

```php
$persona = ["nombre" => "Ana", "edad" => 30, "ciudad" => "Zaragoza"];
$claves  = array_keys($persona);
// ["nombre", "edad", "ciudad"]

// Buscar claves de un valor específico
$arr    = ["a" => 1, "b" => 2, "c" => 1, "d" => 3];
$claves_con_1 = array_keys($arr, 1);
// ["a", "c"]
```

---

### `array_values(array $array): array`
Retorna todos los valores del array con índices numerados desde 0.

```php
$asociativo = ["a" => "x", "b" => "y", "c" => "z"];
$valores    = array_values($asociativo);
// [0 => "x", 1 => "y", 2 => "z"]

// Muy útil para re-indexar después de filter, diff, etc.
$filtrado   = array_filter([1, 2, 3, 4, 5], fn($n) => $n > 2);
// [2 => 3, 3 => 4, 4 => 5]
$reindexado = array_values($filtrado);
// [0 => 3, 1 => 4, 2 => 5]
```

---

### `array_column(array $array, int|string|null $column_key, int|string|null $index_key = null): array`
Extrae una columna de un array multidimensional.

```php
$usuarios = [
    ["id" => 1, "nombre" => "Ana",    "rol" => "admin"],
    ["id" => 2, "nombre" => "Luis",   "rol" => "editor"],
    ["id" => 3, "nombre" => "María",  "rol" => "editor"],
];

// Extraer nombres
$nombres = array_column($usuarios, "nombre");
// ["Ana", "Luis", "María"]

// Indexar por id
$por_id  = array_column($usuarios, "nombre", "id");
// [1 => "Ana", 2 => "Luis", 3 => "María"]

// Obtener filas completas indexadas por clave
$por_id_completo = array_column($usuarios, null, "id");
// [1 => [...fila de Ana...], 2 => [...fila de Luis...], ...]
```

---

## 9. División y Segmentación

### `array_slice(array $array, int $offset, ?int $length = null, bool $preserve_keys = false): array`
Extrae una **porción** del array sin modificarlo.

| Parámetro | Descripción |
|-----------|-------------|
| `$offset` | Inicio (negativo = desde el final) |
| `$length` | Número de elementos (negativo = hasta N desde el final) |
| `$preserve_keys` | Si conservar las claves numéricas originales |

```php
$letras = ["a", "b", "c", "d", "e", "f"];

$porcion = array_slice($letras, 2, 3);
// ["c", "d", "e"]

// Desde el final
$ultimos = array_slice($letras, -2);
// ["e", "f"]

// Con claves preservadas
$con_claves = array_slice($letras, 2, 3, true);
// [2 => "c", 3 => "d", 4 => "e"]

// Paginación
$pagina     = 2;
$por_pagina = 5;
$paginated  = array_slice($todos_los_items, ($pagina - 1) * $por_pagina, $por_pagina);
```

---

### `array_chunk(array $array, int $length, bool $preserve_keys = false): array`
Divide el array en **trozos** de tamaño fijo.

```php
$numeros = range(1, 10);

$trozos = array_chunk($numeros, 3);
// [[1,2,3], [4,5,6], [7,8,9], [10]]

// Procesamiento en lotes
$emails = ["a@a.com", "b@b.com", "c@c.com", "d@d.com", "e@e.com"];
$lotes  = array_chunk($emails, 2);
foreach ($lotes as $lote) {
    // enviar $lote de emails
}
```

---

## 10. Operaciones Matemáticas

### `count(Countable|array $array, int $mode = COUNT_NORMAL): int`
Cuenta el número de elementos. Con `COUNT_RECURSIVE` cuenta todos los niveles.

```php
$simple    = [1, 2, 3, 4, 5];
echo count($simple); // 5

$anidado   = [[1, 2], [3, 4, 5], [6]];
echo count($anidado);                    // 3  (solo nivel raíz)
echo count($anidado, COUNT_RECURSIVE);  // 9  (todos los elementos)
```

---

### `array_sum(array $array): int|float`
Calcula la **suma** de todos los valores numéricos del array.

```php
$numeros = [1, 2, 3, 4, 5];
echo array_sum($numeros); // 15

$precios = [10.5, 20.99, 5.50];
echo array_sum($precios); // 36.99

// Mixto (ignora no-numéricos)
$mixto = [1, "2 manzanas", 3, "cuatro", 5];
echo array_sum($mixto); // 11
```

---

### `array_product(array $array): int|float`
Calcula el **producto** de todos los valores.

```php
$factores = [1, 2, 3, 4, 5];
echo array_product($factores); // 120 (5!)

$decimales = [0.5, 2, 4];
echo array_product($decimales); // 4.0
```

---

### `array_count_values(array $array): array`
Cuenta las ocurrencias de cada valor en el array.

```php
$colores = ["rojo", "azul", "rojo", "verde", "azul", "rojo"];
$conteo  = array_count_values($colores);
// ["rojo" => 3, "azul" => 2, "verde" => 1]

// Análisis de categorías
$tipos = ["A", "B", "A", "C", "B", "A"];
arsort(array_count_values($tipos));
// ["A" => 3, "B" => 2, "C" => 1]
```

---

## 11. Aleatorización

### `shuffle(array &$array): bool`
Mezcla el array **aleatoriamente** (modifica el original y reindexea).

```php
$cartas = ["As", "2", "3", "4", "5", "6", "7", "8", "9", "10", "J", "Q", "K"];
shuffle($cartas);
// Orden aleatorio cada vez

// Para arrays asociativos (perderá las claves originales)
$menu = ["entrada" => "ensalada", "plato" => "pasta", "postre" => "helado"];
shuffle($menu); // OJO: pierde las claves
```

---

### `array_rand(array $array, int $num = 1): int|string|array`
Selecciona **una o varias claves** aleatoriamente.

```php
$premios = ["oro", "plata", "bronce", "participacion"];

// Seleccionar 1 ganador (retorna la clave)
$clave_ganador = array_rand($premios);
echo $premios[$clave_ganador]; // p.ej. "plata"

// Seleccionar 2 ganadores (retorna array de claves)
$claves = array_rand($premios, 2);
$ganadores = array_intersect_key($premios, array_flip($claves));
```

---

## 12. Navegación Interna (Puntero)

PHP mantiene un puntero interno en cada array que puede moverse con estas funciones.

### `current(array|object $array): mixed`
Retorna el elemento en la **posición actual** del puntero.

### `next(array|object &$array): mixed`
Mueve el puntero al **siguiente** elemento y lo retorna.

### `prev(array|object &$array): mixed`
Mueve el puntero al **elemento anterior** y lo retorna.

### `reset(array|object &$array): mixed`
Reinicia el puntero al **primer** elemento y lo retorna.

### `end(array|object &$array): mixed`
Mueve el puntero al **último** elemento y lo retorna.

### `key(array|object $array): int|string|null`
Retorna la **clave** del elemento actual.

```php
$frutas = ["manzana", "pera", "naranja", "uva"];

echo current($frutas); // "manzana"
echo next($frutas);    // "pera"
echo next($frutas);    // "naranja"
echo prev($frutas);    // "pera"
echo end($frutas);     // "uva"
echo key($frutas);     // 3 (índice del elemento actual)
echo reset($frutas);   // "manzana"

// Iteración manual (aunque foreach es preferible)
reset($frutas);
while ($valor = current($frutas)) {
    echo key($frutas) . ": " . $valor . "\n";
    next($frutas);
}
```

---

## 13. Conversión y Serialización

### `implode(string $separator, array $array): string`
Une los elementos del array en un string. `join()` es su alias.

```php
$palabras = ["PHP", "es", "increíble"];
echo implode(" ", $palabras);   // "PHP es increíble"
echo implode(", ", [1, 2, 3]); // "1, 2, 3"

// Construir query SQL
$campos    = ["nombre", "email", "edad"];
$sql_cols  = implode(", ", $campos);
// "nombre, email, edad"

$placeholders = implode(", ", array_fill(0, count($campos), "?"));
// "?, ?, ?"
```

---

### `list()` / Asignación por desestructuración
Asigna variables desde un array (más una construcción del lenguaje que una función).

```php
$coordenadas = [40.4168, -3.7038, 100];
[$latitud, $longitud, $altitud] = $coordenadas;

// Con claves (PHP 7.1+)
$persona = ["nombre" => "Ana", "edad" => 30];
["nombre" => $nombre, "edad" => $edad] = $persona;
echo "$nombre tiene $edad años"; // Ana tiene 30 años

// En foreach
$puntos = [[1, 2], [3, 4], [5, 6]];
foreach ($puntos as [$x, $y]) {
    echo "($x, $y) ";
}
```

---

## 14. Funciones Misceláneas

### `array_map` + `array_filter` + `array_reduce` (Pipeline)
Composición funcional de arrays:

```php
$transacciones = [-50, 200, -30, 150, -100, 500, -20];

$total_ingresos = array_sum(
    array_filter($transacciones, fn($t) => $t > 0)
);
// 850

$total_gastos = array_sum(
    array_filter($transacciones, fn($t) => $t < 0)
);
// -200
```

---

### `compact` + `extract` (transferencia de variables)

```php
// Desde variables a array
$host = "localhost";
$user = "root";
$pass = "secret";
$db_config = compact("host", "user", "pass");

// Desde array a variables
extract($db_config, EXTR_PREFIX_ALL, "db");
echo $db_host; // "localhost"
```

---

### `array_map(null, ...)` — Transposición / Zip

```php
$nombres = ["Ana", "Luis", "María"];
$edades  = [30, 25, 35];
$ciudades = ["Zaragoza", "Madrid", "Barcelona"];

$combinado = array_map(null, $nombres, $edades, $ciudades);
// [
//   ["Ana",   30, "Zaragoza"],
//   ["Luis",  25, "Madrid"],
//   ["María", 35, "Barcelona"]
// ]
```

---

### Resumen de Flags de Ordenación

| Flag | Descripción |
|------|-------------|
| `SORT_REGULAR` | Comparación normal (por defecto) |
| `SORT_NUMERIC` | Comparación numérica |
| `SORT_STRING` | Comparación como cadenas |
| `SORT_LOCALE_STRING` | Por configuración regional |
| `SORT_NATURAL` | Orden natural (como natsort) |
| `SORT_FLAG_CASE` | Insensible a mayúsculas (combinable) |
| `SORT_ASC` | Ascendente (para array_multisort) |
| `SORT_DESC` | Descendente (para array_multisort) |

---

## 🧠 Mapa Mental

```
PHP ARRAY FUNCTIONS
│
├── 🏗️ CREACIÓN
│   ├── array() / []         ── Crear array literal
│   ├── array_fill()         ── Rellenar con un valor
│   ├── array_fill_keys()    ── Rellenar con claves predefinidas
│   ├── range()              ── Rango de valores
│   ├── compact()            ── Variables → array
│   └── extract()            ── Array → variables
│
├── ➕➖ AÑADIR / ELIMINAR
│   ├── array_push()         ── Añadir al final
│   ├── array_pop()          ── Extraer del final
│   ├── array_shift()        ── Extraer del inicio
│   ├── array_unshift()      ── Añadir al inicio
│   └── array_splice()       ── Insertar/eliminar en posición
│
├── 🔍 BÚSQUEDA
│   ├── in_array()           ── ¿Existe el valor?
│   ├── array_search()       ── Buscar → clave
│   ├── array_key_exists()   ── ¿Existe la clave?
│   ├── array_key_first()    ── Primera clave
│   └── array_key_last()     ── Última clave
│
├── 🔀 ORDENACIÓN
│   ├── Por valor
│   │   ├── sort()           ── Ascendente (reindexado)
│   │   ├── rsort()          ── Descendente (reindexado)
│   │   ├── asort()          ── Ascendente (preserva claves)
│   │   └── arsort()         ── Descendente (preserva claves)
│   ├── Por clave
│   │   ├── ksort()          ── Claves ascendente
│   │   └── krsort()         ── Claves descendente
│   ├── Personalizada
│   │   ├── usort()          ── Callback por valor
│   │   ├── uasort()         ── Callback valor + claves
│   │   └── uksort()         ── Callback por clave
│   └── Especial
│       ├── natsort()        ── Orden natural
│       ├── natcasesort()    ── Natural insensible
│       └── array_multisort()── Múltiples arrays
│
├── 🔗 COMBINACIÓN / FUSIÓN
│   ├── array_merge()            ── Fusionar arrays
│   ├── array_merge_recursive()  ── Fusionar recursivo
│   ├── array_combine()          ── Claves + valores → array
│   ├── array_replace()          ── Reemplazar elementos
│   └── array_replace_recursive()── Reemplazar recursivo
│
├── ↔️ COMPARACIÓN
│   ├── Por valor
│   │   ├── array_diff()         ── Diferencia de valores
│   │   └── array_intersect()    ── Intersección de valores
│   ├── Por clave
│   │   ├── array_diff_key()     ── Diferencia de claves
│   │   └── array_intersect_key()── Intersección de claves
│   └── Por clave+valor
│       ├── array_diff_assoc()       ── Diferencia clave+valor
│       └── array_intersect_assoc()  ── Intersección clave+valor
│
├── ⚙️ TRANSFORMACIÓN
│   ├── array_map()          ── Aplicar función → nuevo array
│   ├── array_filter()       ── Filtrar elementos
│   ├── array_reduce()       ── Reducir a un valor
│   ├── array_walk()         ── Modificar in-place
│   ├── array_walk_recursive()── Modificar recursivo
│   ├── array_flip()         ── Intercambiar clave↔valor
│   ├── array_reverse()      ── Invertir orden
│   ├── array_unique()       ── Eliminar duplicados
│   └── array_pad()          ── Rellenar hasta longitud
│
├── 🗝️ CLAVES Y VALORES
│   ├── array_keys()         ── Obtener todas las claves
│   ├── array_values()       ── Obtener todos los valores
│   └── array_column()       ── Extraer columna
│
├── ✂️ DIVISIÓN
│   ├── array_slice()        ── Extraer porción
│   └── array_chunk()        ── Dividir en trozos
│
├── 🔢 MATEMÁTICAS
│   ├── count()              ── Contar elementos
│   ├── array_sum()          ── Suma de valores
│   ├── array_product()      ── Producto de valores
│   └── array_count_values() ── Frecuencia de valores
│
├── 🎲 ALEATORIEDAD
│   ├── shuffle()            ── Mezclar aleatoriamente
│   └── array_rand()         ── Claves aleatorias
│
├── 🔄 PUNTERO INTERNO
│   ├── current()            ── Elemento actual
│   ├── next()               ── Avanzar puntero
│   ├── prev()               ── Retroceder puntero
│   ├── reset()              ── Ir al principio
│   ├── end()                ── Ir al final
│   └── key()                ── Clave actual
│
└── 🔤 CONVERSIÓN
    ├── implode() / join()   ── Array → string
    └── list() / []          ── Desestructurar array
```

---

## 📊 Tabla de Referencia Rápida

| Función | Modifica original | Retorna | Preserva claves |
|---------|:-----------------:|---------|:---------------:|
| `sort()` | ✅ | bool | ❌ |
| `asort()` | ✅ | bool | ✅ |
| `ksort()` | ✅ | bool | ✅ |
| `array_push()` | ✅ | int (nuevo count) | ✅ |
| `array_pop()` | ✅ | mixed (elemento) | ✅ |
| `array_shift()` | ✅ | mixed (elemento) | ❌ |
| `array_splice()` | ✅ | array (eliminados) | ❌ |
| `array_map()` | ❌ | array nuevo | ✅ (asoc.) |
| `array_filter()` | ❌ | array nuevo | ✅ |
| `array_slice()` | ❌ | array nuevo | configurable |
| `array_merge()` | ❌ | array nuevo | ❌ (num.) |
| `array_unique()` | ❌ | array nuevo | ✅ |
| `array_reverse()` | ❌ | array nuevo | configurable |
| `shuffle()` | ✅ | bool | ❌ |
| `array_walk()` | ✅ | bool | ✅ |

---

## 💡 Consejos y Buenas Prácticas

1. **Preferir `array_values()`** después de `array_filter()` si necesitas índices continuos.
2. **`array_key_exists()` vs `isset()`**: usa `array_key_exists()` cuando el valor puede ser `null`.
3. **`array_map()` para transformar**, `array_filter()` para seleccionar, `array_reduce()` para acumular.
4. **Evitar `shuffle()` en arrays asociativos** (pierde las claves).
5. **`array_column()` es extremadamente útil** para trabajar con resultados de base de datos.
6. **`array_splice()` modifica el array original** — usa `array_slice()` si no quieres modificarlo.
7. **Combina funciones** en pipelines para código más limpio y expresivo:

```php
// Obtener los 3 productos más caros con stock > 0
$top3 = array_slice(
    array_reverse(
        array_filter($productos, fn($p) => $p["stock"] > 0)
    ),
    0, 3
);
```

---

*Documentación basada en PHP 8.4 — Generado para desarrolladores PHP*

