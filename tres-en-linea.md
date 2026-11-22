<html>
<body>
<!--StartFragment--><h1><span>Tres en Línea</span></h1><h2><span>1. Descripción general</span></h2><p><span>Tres en Línea es una aplicación de escritorio desarrollada en Java que permite a dos jugadores competir en un tablero de 3 × 3. El objetivo es formar una línea de tres símbolos iguales, ya sea horizontal, vertical o diagonal.</span></p><p><span>El sistema permite registrar usuarios, iniciar sesión, jugar partidas locales, guardar resultados en Supabase, consultar estadísticas personales y visualizar una tabla de posiciones.</span></p><h2><span>2. Características principales</span></h2><ul><li><p><strong><span>Registro de usuarios:</span></strong><span> creación de cuentas.</span></p></li><li><p><strong><span>Inicio de sesión:</span></strong><span> acceso mediante credenciales.</span></p></li><li><p><strong><span>Partidas para dos jugadores:</span></strong><span> juego local entre dos usuarios registrados.</span></p></li><li><p><strong><span>Tablero de 3 × 3:</span></strong><span> turnos alternados con los símbolos X y O.</span></p></li><li><p><strong><span>Detección de resultados:</span></strong><span> identificación de victorias y empates.</span></p></li><li><p><strong><span>Guardado de partidas:</span></strong><span> almacenamiento de resultados en Supabase.</span></p></li><li><p><strong><span>Ranking:</span></strong><span> consulta de estadísticas y clasificación de jugadores.</span></p></li><li><p><strong><span>Mi Perfil:</span></strong><span> consulta de partidas jugadas, victorias, empates y derrotas.</span></p></li><li><p><strong><span>Actualización de estadísticas:</span></strong><span> actualización de la información del perfil y del ranking.</span></p></li></ul><h2><span>3. Reglas del juego</span></h2>
Parámetro | Regla
-- | --
Tablero | 3 × 3 casillas
Jugadores | 2
Símbolos | X y O
Turnos | Alternados
Victoria | Completar una fila, columna o diagonal
Empate | Ocupar las nueve casillas sin ganador
Ranking | Ordenado por cantidad de victorias

<h2><span>6. Base de datos y autenticación</span></h2><p><span>El proyecto utiliza Supabase para gestionar la autenticación de los usuarios y almacenar la información de las partidas.</span></p><p><span>Se gestionan los siguientes datos:</span></p><ul><li><p><span>Información de los jugadores registrados.</span></p></li><li><p><span>Identificación de los participantes.</span></p></li><li><p><span>Resultados de las partidas.</span></p></li><li><p><span>Fechas de inicio y finalización.</span></p></li><li><p><span>Estadísticas utilizadas para el ranking y Mi Perfil.</span></p></li></ul><p><span>La autenticación se realiza mediante Supabase Auth y la información de los jugadores se almacena en la base de datos.</span></p><h2><span>7. Instalación y ejecución</span></h2><h3><span>Requisitos previos</span></h3><ul><li><p><span>Java JDK.</span></p></li><li><p><span>IntelliJ IDEA.</span></p></li><li><p><span>Maven.</span></p></li><li><p><span>Proyecto configurado en Supabase.</span></p></li></ul><h3><span>Pasos para ejecutar</span></h3><ol start="1"><li><p><span>Clonar o descargar el repositorio.</span></p></li><li><p><span>Abrir el proyecto desde IntelliJ IDEA.</span></p></li><li><p><span>Esperar a que Maven descargue las dependencias.</span></p></li><li><p><span>Configurar la variable de entorno </span><code><span>SUPABASE_PUBLISHABLE_KEY</span></code><span> con la clave pública del proyecto Supabase.</span></p></li><li><p><span>Ejecutar la clase </span><code><span>Aplicacion.java</span></code><span>.</span></p></li></ol><h3><span>Ejecutar las pruebas</span></h3><p><span>Desde la terminal de IntelliJ:</span></p><pre><code><span>mvn test</span></code></pre><p><span>Este comando ejecuta las pruebas unitarias del proyecto.</span></p><h2><span>8. Documentación</span></h2><p><span>Los requerimientos funcionales, no funcionales, el objetivo y el alcance del sistema se encuentran documentados en el archivo </span><a href="REQUERIMIENTOS.md"><span>REQUERIMIENTOS.md</span></a><span>.</span></p><h2><span>9. Autores y asesor</span></h2><p><strong><span>Autores:</span></strong></p><ul><li><p><span>Duvan Leon — </span><a href="https://github.com/soyfelpo"><span>@soyfelpo</span></a></p></li><li><p><span>Johan Jimenez</span></p></li><li><p><span>Giovanni Briseño — </span><a href="https://github.com/vinnikam"><span>@vinnikam</span></a></p></li></ul><!--EndFragment-->
</body>
</html># Tres en Línea

## 1. Descripción general

Tres en Línea es una aplicación de escritorio desarrollada en Java que permite a dos jugadores competir en un tablero de 3 × 3. El objetivo es formar una línea de tres símbolos iguales, ya sea horizontal, vertical o diagonal.

El sistema permite registrar usuarios, iniciar sesión, jugar partidas locales, guardar resultados en Supabase, consultar estadísticas personales y visualizar una tabla de posiciones.

## 2. Características principales

- **Registro de usuarios:** creación de cuentas.
- **Inicio de sesión:** acceso mediante credenciales.
- **Partidas para dos jugadores:** juego local entre dos usuarios registrados.
- **Tablero de 3 × 3:** turnos alternados con los símbolos X y O.
- **Detección de resultados:** identificación de victorias y empates.
- **Guardado de partidas:** almacenamiento de resultados en Supabase.
- **Ranking:** consulta de estadísticas y clasificación de jugadores.
- **Mi Perfil:** consulta de partidas jugadas, victorias, empates y derrotas.
- **Actualización de estadísticas:** actualización de la información del perfil y del ranking.

## 3. Reglas del juego

| Parámetro | Regla |
|---|---|
| Tablero | 3 × 3 casillas |
| Jugadores | 2 |
| Símbolos | X y O |
| Turnos | Alternados |
| Victoria | Completar una fila, columna o diagonal |
| Empate | Ocupar las nueve casillas sin ganador |
| Ranking | Ordenado por cantidad de victorias |

## 4. Tecnologías utilizadas

- **Java:** lenguaje de programación.
- **IntelliJ IDEA:** entorno de desarrollo.
- **Maven:** gestión del proyecto y dependencias.
- **Swing:** creación de interfaces gráficas.
- **Supabase:** autenticación y almacenamiento de información.
- **JUnit 5:** pruebas unitarias.
- **DAO:** patrón utilizado para separar el acceso a los datos.

## 5. Estructura del proyecto

```text
TresEnLinea/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── edu.universidadlibre/
│   │   │       ├── configuracion/
│   │   │       ├── dao/
│   │   │       ├── modelo/
│   │   │       ├── presentacion/
│   │   │       ├── servicio/
│   │   │       └── Aplicacion.java
│   │   │
│   │   └── resources/
│   │
│   └── test/
│       └── java/
│           └── edu.universidadlibre/
│               ├── configuracion/
│               ├── dao/
│               ├── modelo/
│               └── servicio/
│
├── .gitignore
└── pom.xml
```

### Descripción de los paquetes

| Paquete | Responsabilidad |
|---|---|
| `configuracion` | Gestiona la conexión y sesión con Supabase. |
| `dao` | Contiene las clases de acceso a los datos. |
| `modelo` | Contiene las clases que representan los jugadores y las partidas. |
| `presentacion` | Contiene las ventanas e interfaces gráficas desarrolladas con Swing. |
| `servicio` | Gestiona la lógica de los servicios de la aplicación. |

## 6. Base de datos y autenticación

El proyecto utiliza Supabase para gestionar la autenticación de los usuarios y almacenar la información de las partidas.

Se gestionan los siguientes datos:

- Información de los jugadores registrados.
- Identificación de los participantes.
- Resultados de las partidas.
- Fechas de inicio y finalización.
- Estadísticas utilizadas para el ranking y Mi Perfil.

La autenticación se realiza mediante Supabase Auth y la información de los jugadores se almacena en la base de datos.

## 7. Instalación y ejecución

### Requisitos previos

- Java JDK.
- IntelliJ IDEA.
- Maven.
- Proyecto configurado en Supabase.

### Pasos para ejecutar

1. Clonar o descargar el repositorio.
2. Abrir el proyecto desde IntelliJ IDEA.
3. Esperar a que Maven descargue las dependencias.
4. Configurar la variable de entorno `SUPABASE_PUBLISHABLE_KEY` con la clave pública del proyecto Supabase.
5. Ejecutar la clase `Aplicacion.java`.

### Ejecutar las pruebas

Desde la terminal de IntelliJ:

```bash
mvn test
```

Este comando ejecuta las pruebas unitarias del proyecto.

## 8. Documentación

Los requerimientos funcionales, no funcionales, el objetivo y el alcance del sistema se encuentran documentados en el archivo [[REQUERIMIENTOS.md](https://github.com/soyfelpo/TRESLINEA/wiki/tres-en-linea/REQUERIMIENTOS.md)](REQUERIMIENTOS.md).

## 9. Autores y asesor

**Autores:**
- Duvan Leon — [[@soyfelpo](https://github.com/soyfelpo)](https://github.com/soyfelpo)
- Johan Jimenez
- Giovanni Briseño — [[@vinnikam](https://github.com/vinnikam)](https://github.com/vinnikam)
