# Piscina 42 · Fundación Telefónica

Ejercicios que hice durante la Piscina de 42: un mes intensivo de Shell y C en el que se aprende a programar resolviendo proyectos y corrigiéndose entre compañeros, sin profesores ni clases.

## Estructura

| Carpeta | Tema | Contenido |
|---|---|---|
| [`Shell00`](Shell00) | Primeros pasos en la terminal | Ficheros, permisos, enlaces, SSH, Git básico y `file`/`magic` |
| [`Shell01`](Shell01) | Scripts de shell | Pipes y filtros: `find`, `awk`, `sed`, `cut`, `sort`, `tr` |
| [`C00`](C00) | Introducción a C | Escribir en pantalla con `write`, bucles y números |
| [`C06`](C06) | Argumentos de programa | Trabajar con `argc` y `argv` |
| [`C07`](C07) | Memoria dinámica | `malloc` y reservar memoria para cadenas y arrays |
| [`Rush00`](Rush00) | Proyecto en grupo | Dibujar rectángulos con caracteres |
| [`Rush01`](Rush01) | Proyecto en grupo (sin terminar) | Puzzle de rascacielos 4×4 |

---

## Shell00: la terminal

| Ejercicio | Qué hace |
|---|---|
| ex00 | Crear un fichero `z` que contiene `Z` |
| ex01 | `testShell00.tar`: un fichero con permisos, tamaño y fecha exactos |
| ex02 | `exo2.tar`: estructura de ficheros con enlaces duros y simbólicos |
| ex03 | Generar una clave SSH y entregar la clave **pública** |
| ex04 | `midLS`: un `ls` con opciones concretas de orden y formato |
| ex05 | `git_commit.sh`: mostrar los hashes de los últimos 5 commits |
| ex06 | `git_ignore.sh`: listar los ficheros que Git está ignorando |
| ex07 | Usar `diff` y `patch` para pasar de un fichero `a` a otro `b` |
| ex08 | `clean`: borrar ficheros temporales (`*~` y `#*#`) con `find` |
| ex09 | `ft_magic`: regla para que `file` reconozca un tipo de fichero propio |

**Lo que aprendí:** cómo funcionan los permisos de Unix (`chmod`, `touch -t`), la diferencia entre enlaces duros y simbólicos, empaquetar con `tar`, autenticarme con claves SSH y los comandos básicos de Git. También que en la terminal cada detalle cuenta: un permiso o una fecha mal puesta y el ejercicio no vale.

## Shell01: scripts y pipes

| Ejercicio | Qué hace |
|---|---|
| ex01 `print_groups.sh` | Muestra los grupos del usuario `$FT_USER` separados por comas |
| ex02 `find_sh.sh` | Busca los scripts `.sh` y muestra su nombre sin extensión |
| ex03 `count_files.sh` | Cuenta ficheros y carpetas del directorio actual |
| ex04 `MAC.sh` | Muestra las direcciones MAC de la máquina |
| ex05 | Fichero con un nombre lleno de caracteres especiales (`"\?$*'MaRViN'*$?\"`) |
| ex06 `skip.sh` | Muestra una de cada dos líneas de `ls -l` |
| ex07 `r_wssap.sh` | Procesa `/etc/passwd`: filtra, invierte, ordena y formatea los usuarios |

**Lo que aprendí:** encadenar comandos con pipes para transformar datos paso a paso, usar `awk` para filtrar líneas y columnas, variables de entorno en scripts, y cómo escapar caracteres especiales en la shell.

## C00: primeros programas en C

| Ejercicio | Función |
|---|---|
| ex00 | `ft_putchar`: escribir un carácter |
| ex01 | `ft_print_alphabet`: el alfabeto de la `a` a la `z` |
| ex02 | `ft_print_reverse_alphabet`: el alfabeto al revés |
| ex03 | `ft_print_numbers`: los dígitos del 0 al 9 |
| ex04 | `ft_is_negative`: indicar si un número es negativo o positivo |
| ex05 | `ft_print_comb`: combinaciones de tres dígitos distintos en orden creciente |
| ex06 | `ft_print_comb2`: combinaciones de dos números de dos cifras |
| ex07 | `ft_putnbr`: escribir un número entero (incluido `INT_MIN`) |

**Lo que aprendí:** a escribir solo con `write` (sin `printf`), que los caracteres son números en la tabla ASCII, a usar bucles anidados y a pensar en los casos límite como el entero más pequeño.

## C06: argumentos del programa

| Ejercicio | Función |
|---|---|
| ex00 `ft_print_program_name` | Muestra el nombre del programa (`argv[0]`) |
| ex01 `ft_print_params` | Muestra cada argumento en una línea |
| ex02 `ft_rev_params` | Muestra los argumentos en orden inverso |
| ex03 `ft_sort_params` | Ordena los argumentos alfabéticamente con mi propio `ft_strcmp` |

**Lo que aprendí:** cómo recibe un programa sus argumentos (`argc`/`argv`), qué es un array de punteros a cadenas y cómo ordenarlo intercambiando punteros en lugar de copiar las cadenas.

## C07: memoria dinámica

| Ejercicio | Función |
|---|---|
| ex00 `ft_strdup` | Duplicar una cadena en memoria nueva |
| ex01 `ft_range` | Crear un array con los enteros entre `min` y `max` |
| ex02 `ft_ultimate_range` | Lo mismo, pero devolviendo el array a través de un puntero doble |

**Lo que aprendí:** a reservar memoria con `malloc`, calcular cuánta hace falta, comprobar si la reserva falla y trabajar con punteros dobles para devolver datos desde una función.

## Rush00: rectángulos (proyecto en grupo)

Cada ejercicio tiene una función `rush(x, y)` que dibuja un rectángulo de `x` columnas por `y` filas, con distintos caracteres en las esquinas, los bordes y el interior según la variante (ex00 a ex03).

**Lo que aprendí:** a trabajar en equipo bajo presión de tiempo, repartir tareas y explicar el código en la defensa. Técnicamente, a recorrer una cuadrícula con dos bucles y decidir qué carácter va en cada posición.

## Rush01: rascacielos (proyecto en grupo, sin terminar)

Intento de resolver el puzzle *skyscrapers* en un tablero 4×4: a partir de las vistas desde cada lado, colocar edificios de altura 1 a 4 sin repetir en filas ni columnas. El código está a medias: valida la entrada y empieza a construir la matriz, pero no compila todavía.

**Lo que aprendí:** a descomponer un problema grande (validar, parsear, resolver, imprimir) y lo importante que es planificar antes de escribir código cuando el tiempo es limitado.

---

## Compilar los ejercicios

Los ejercicios de C se compilan con las flags de 42:

```sh
cc -Wall -Wextra -Werror ft_ejemplo.c main.c
```

Los ficheros compilados (`a.out`, ejecutables) no se suben al repositorio; están en el `.gitignore`.
