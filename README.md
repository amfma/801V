# amfrustlox: intérprete del lenguaje Lox implementado en Rust

Proyecto Capstone 2026 · Duoc UC, Escuela de Informática y Telecomunicaciones · Ingeniería en Informática

**amfrustlox** (también llamado *JRlox* en la documentación del proyecto) es una implementación en Rust de un intérprete de recorrido de árbol (*tree-walk*) para **Lox**, el lenguaje de programación diseñado por Robert Nystrom en el libro *Crafting Interpreters*. Es la contraparte en Rust de la implementación de referencia, **jlox**, escrita en Java.

> Estado del proyecto: el intérprete está completo en sus funciones (variables, control de flujo, funciones, closures, clases y herencia) y cuenta con una amplia batería de pruebas. Aún no cumple la meta de rendimiento en todos los *benchmarks* y no se considera una versión 1.0 (ver [Estado y resultados](#estado-y-resultados)).

## Tabla de contenidos

1. [Descripción](#descripción)
2. [Tecnologías utilizadas](#tecnologías-utilizadas)
3. [Instrucciones para ejecutar el proyecto localmente](#instrucciones-para-ejecutar-el-proyecto-localmente)
4. [Integrantes del equipo y roles](#integrantes-del-equipo-y-roles)
5. [Metodología de trabajo](#metodología-de-trabajo)
6. [Arquitectura de la solución](#arquitectura-de-la-solución)
7. [Estado y resultados](#estado-y-resultados)
8. [Estructura del repositorio](#estructura-del-repositorio)

## Descripción

### Qué hace

Lee un programa escrito en Lox, ya sea desde un archivo o de forma interactiva (REPL), y lo ejecuta. Para ello recorre cuatro etapas:

1. **Análisis léxico** (`token.rs`): convierte el texto en una lista de *tokens*.
2. **Análisis sintáctico** (`parser.rs`): construye el árbol de sintaxis abstracta (AST) y recupera varios errores de sintaxis en una sola pasada.
3. **Resolución de variables** (`resolver.rs`): calcula a cuántos ámbitos de distancia está cada variable y detecta errores estáticos (por ejemplo, `return` fuera de una función).
4. **Evaluación** (`interpreter.rs`): recorre el AST y ejecuta el programa.

Soporta números, cadenas, booleanos y `nil`; variables y ámbitos; `if`, `while` y `for`; funciones y *closures*; clases, métodos, `this`, inicializadores y herencia con `super`; y la función nativa `clock()`. Los errores se informan con línea y, para los errores en operadores, con la columna y un fragmento del código fuente.

Ejemplo:

```lox
class Saludo {
  init(nombre) { this.nombre = nombre; }
  decir() { print "Hola, " + this.nombre + "!"; }
}
Saludo("mundo").decir();   // Hola, mundo!
```

### A quién va dirigido

A aficionados a los lenguajes de programación, entusiastas y estudiantes que quieran estudiar o experimentar con la implementación de un intérprete, y a quienes busquen una implementación de Lox en Rust que no dependa de la máquina virtual de Java.

### Qué problema resuelve

La implementación canónica de Lox (jlox) corre sobre la máquina virtual de Java (JVM), que agrega una capa de abstracción y depende de un recolector de basura; esto penaliza el rendimiento en programas largos o complejos. amfrustlox propone una alternativa en Rust: genera un ejecutable nativo, sin JVM y sin recolector de basura, con la seguridad de memoria que Rust garantiza en tiempo de compilación.

**Objetivo e hipótesis:** el intérprete en Rust debería ser al menos un 10 % más rápido que jlox (tiempo de amfrustlox / tiempo de jlox ≤ 0,90). Los resultados obtenidos se resumen en [Estado y resultados](#estado-y-resultados).

## Tecnologías utilizadas

| Ámbito | Tecnología |
|---|---|
| Lenguaje | Rust (edición 2024, requiere Rust 1.88 o superior) |
| Gestión de paquetes, compilación, pruebas y documentación | Cargo (`cargo build`, `cargo test`, `cargo doc`) |
| Asignador de memoria (opcional, activo por defecto) | [mimalloc](https://crates.io/crates/mimalloc) |
| Análisis estático | Clippy |
| Control de versiones | Git y GitHub |
| Entorno de desarrollo | Visual Studio Code |
| Benchmarks | Python 3 (solo biblioteca estándar) y una JDK de Java, solo la primera vez, para compilar jlox como referencia |
| Contenedores (opcional) | Docker y Docker Compose |
| Diagramas | Mermaid (UML) y diagrama de arquitectura en PNG |

El proyecto no utiliza base de datos ni servicios en la nube, y no tiene dependencias externas más allá de `mimalloc`, que es opcional.

## Instrucciones para ejecutar el proyecto localmente

### Requisitos

- [Rust](https://www.rust-lang.org/tools/install) 1.88 o superior (incluye `cargo`).
- Un compilador de C (por ejemplo `gcc` o `clang`), necesario solo para compilar `mimalloc`. Si no se dispone de uno, agregue `--no-default-features` a los comandos de `cargo` para usar el asignador del sistema.

### Pasos

```bash
# 1. Clonar el repositorio y entrar a la carpeta de la aplicación
git clone https://github.com/amfma/801V.git
cd "801V/RustLox/Fase 2/Aplicacion/amfrustlox"

# 2. Compilar (modo release, optimizado)
cargo build --release

# 3. Ejecutar un programa Lox
cargo run --release -- examples/sieve_145.lox
#    o directamente el binario:
./target/release/amfrustlox examples/sieve_145.lox

# 4. Ejecutar el modo interactivo (REPL); termine con Ctrl+D
cargo run --release
```

En el REPL, el estado se conserva entre líneas:

```text
>>> var a = 1 + 2;
>>> print a;
3
```

### Ejecución con Docker (opcional)

Si no desea instalar Rust, puede usar Docker (con el plugin Compose). Los archivos `Dockerfile`, `docker-compose.yml` y `.dockerignore` están en la carpeta `amfrustlox`, junto a `Cargo.toml`. La imagen se construye en dos etapas (compilación con Rust y una imagen final pequeña solo con el binario) y el programa corre con un usuario sin privilegios.

```bash
cd "801V/RustLox/Fase 2/Aplicacion/amfrustlox"

# Construir la imagen
docker build -t amfrustlox .

# Ejecutar el programa de ejemplo incluido en la imagen
docker run --rm amfrustlox /ejemplos/sieve_145.lox

# Ejecutar un programa propio: se monta la carpeta actual en /programas
docker run --rm -v "$PWD":/programas:ro amfrustlox mi_programa.lox

# Modo interactivo (REPL); termine con Ctrl+D
docker run --rm -it amfrustlox

# Compilar y ejecutar la batería de pruebas dentro de Docker
docker build --target test .
```

Con Docker Compose, lo mismo se resume en:

```bash
docker compose run --rm ejemplo    # ejecuta examples/sieve_145.lox
docker compose run --rm repl       # REPL interactivo
docker compose run --rm pruebas    # pruebas
```

El intérprete no lee variables de entorno, por lo que no hay archivo `.env` ni variables que configurar.

### Pruebas

```bash
cargo test                 # pruebas unitarias y de integración
```

Los programas Lox usados por las pruebas de integración están en `tests/lox/`, y la salida esperada del ejemplo de la criba de Eratóstenes está en `tests/golden/`.

### Documentación del código y benchmarks

```bash
# Documentación generada con rustdoc (incluye elementos privados)
cargo doc --no-deps --document-private-items --open

# Comparación de rendimiento contra jlox (los tiempos de jlox ya están guardados en baseline.json)
python3 benchmarks/run_benchmarks.py --jlox-from benchmarks/baseline.json
```

Las instrucciones completas para los benchmarks, incluida la compilación inicial de jlox, están en [`benchmarks/README.md`](RustLox/Fase%202/Aplicacion/amfrustlox/benchmarks/README.md) (en inglés).

### Códigos de salida

| Código | Significado |
|---|---|
| `0` | Ejecución correcta |
| `64` | Uso incorrecto (demasiados argumentos) |
| `65` | Error de análisis léxico, sintáctico o de resolución |
| `70` | Error en tiempo de ejecución |
| `74` | No se pudo leer el archivo |

## Integrantes del equipo y roles

| Integrante | Roles |
|---|---|
| Andrés Mpodozis Frigerio | Desarrollo del intérprete, arquitectura y diseño de software, pruebas y *benchmarking*, documentación |

Se trata de un proyecto **unipersonal**: el integrante asume todos los roles.

## Metodología de trabajo

Al ser un proyecto de una sola persona, no se aplica directamente un marco como Scrum o Kanban. Se utiliza una metodología propia que combina elementos de tres enfoques:

- **Lean**: minimizar los tiempos no productivos, apoyándose en las herramientas nativas de Cargo para gestionar pruebas y documentación.
- **Ágil**: desarrollo en iteraciones de 1 a 2 semanas, con entregables al cierre de cada una cuando corresponde.
- **Desarrollo guiado por pruebas (TDD)**: se parte de una lista de pruebas que cada módulo debe pasar y se sigue el ciclo rojo, verde y refactorizar.

El desarrollo avanzó por fases, cada una apoyada en la anterior: entrada y analizador léxico, AST y parser, evaluador y control de flujo, funciones y bloques, métodos y clases, optimización y *benchmarking*.

## Arquitectura de la solución

El intérprete es una biblioteca de Rust (`lib.rs`) con un binario delgado (`main.rs`). El flujo de datos es lineal: el texto fuente se convierte en tokens, los tokens en un AST, el resolver anota ese AST con las profundidades de ámbito, y el intérprete lo ejecuta usando una capa de *runtime* (ámbitos, funciones y clases).

```mermaid
flowchart TD
    main["main.rs"] --> runner["runner.rs<br/>ejecución de archivos, REPL, códigos de salida"]
    runner --> token

    subgraph Pipeline
        token["token.rs<br/>texto a tokens"] --> parser["parser.rs<br/>tokens a AST"]
        parser --> resolver["resolver.rs<br/>profundidad de ámbitos"]
        resolver --> interp["interpreter.rs<br/>ejecuta el AST"]
    end

    subgraph Runtime
        callable["callable.rs<br/>funciones y clases"] --> env["environment.rs<br/>cadena de ámbitos"]
    end

    interp --> callable
    interp --> env

    subgraph Compartidos["Compartidos por todas las capas"]
        err["error.rs<br/>errores y diagnósticos"]
        fx["fxhash.rs<br/>función hash rápida"]
    end
```

| Componente | Responsabilidad |
|---|---|
| `main.rs` | Punto de entrada: elige entre REPL y ejecución de un archivo según los argumentos y lo ejecuta en un hilo con pila grande (la recursión de Lox usa la pila de Rust). |
| `runner.rs` | Orquesta las cuatro etapas, el REPL y la conversión de errores en códigos de salida. |
| `token.rs` | `Scanner` y `Token`. |
| `parser.rs` | Tipos del AST (`Expr`, `Stmt`, `Operator`) y el parser de descenso recursivo. |
| `resolver.rs` | Pasada estática: distancias de variables y errores como `return` fuera de funciones. |
| `interpreter.rs` | Evaluador y tipo de valor en ejecución (`Value`). |
| `environment.rs` | Ámbitos léxicos enlazados. |
| `callable.rs` | Funciones, funciones nativas, clases, instancias y métodos enlazados. |
| `error.rs` | Tipos `Error` y `Diagnostic`. |
| `fxhash.rs` | Función hash rápida para los mapas internos. |

Material adicional (en inglés, igual que la documentación interna del código):

- [Diagrama de arquitectura (PNG)](RustLox/Fase%202/Evidencias%20Proyecto/Evidencia%20Documentacion/Arquitectura/DiagramaArquitectura.png)
- [Diagramas UML de clases y de secuencia](RustLox/Fase%202/Evidencias%20Proyecto/Evidencia%20Documentacion/Diagramas/DiagramasUML.md)
- Documentación de la API generada con rustdoc, en `RustLox/Fase 2/Evidencias Proyecto/Evidencia Documentacion/Docfiles/`.

## Estado y resultados

- La batería de pruebas pasa completa (pruebas unitarias por módulo y pruebas de integración con programas Lox y con la línea de comandos).
- En los *benchmarks* comparados con jlox, amfrustlox es más rápido en algunas operaciones (por ejemplo, llamadas a métodos y acceso a propiedades) y más lento en otras (por ejemplo, llamadas a funciones, comparación de cadenas e instanciación). **La meta de ser un 10 % más rápido que jlox no se cumple aún de forma general.** El detalle está en la presentación del proyecto, en `RustLox/Fase 2/Evidencias Proyecto/Evidencia Documentacion/`.
- Líneas de mejora identificadas: representación de cadenas, pasadas de optimización y refactorización de las llamadas a funciones y métodos.

## Estructura del repositorio

```text
RustLox/
├── Fase 1/                               Evidencias de la Fase 1 (definición del proyecto)
└── Fase 2/
    ├── Aplicacion/amfrustlox/            Código fuente del intérprete
    │   ├── src/                          Módulos del intérprete y sus pruebas unitarias
    │   ├── tests/                        Pruebas de integración, programas Lox y salidas esperadas
    │   ├── examples/                     Programas Lox de ejemplo
    │   └── benchmarks/                   Programas y script de comparación con jlox
    │   ├── Dockerfile, docker-compose.yml, .dockerignore   Ejecución con Docker
    ├── Evidencias Proyecto/
    │   └── Evidencia Documentacion/      Arquitectura, diagramas UML, rustdoc y presentación
    ├── Evidencias Grupales/              Guías y planillas de evaluación
    └── Evidencias Individuales/          Diario de reflexión
```
