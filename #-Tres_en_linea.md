Welcome to the Tres_en_linea wiki!

# Sistema de Tres en Línea

Juego para dos jugadores que compiten por formar una línea de tres símbolos iguales en un tablero de 3 × 3. El sistema permite registrar e iniciar sesión con una cuenta, jugar partidas, guardar sus resultados en Supabase y consultar una tabla de posiciones.

---

## Características principales

* **Registro de usuarios:** Cada jugador puede crear una cuenta con nombre de usuario y contraseña.
* **Inicio de sesión:** Los usuarios pueden ingresar a su cuenta para jugar.
* **Partida para dos jugadores:** Dos usuarios registrados participan en una partida local.
* **Tablero de 3 × 3:** Los jugadores colocan sus símbolos por turnos.
* **Detección del resultado:** El sistema identifica una victoria o un empate.
* **Guardado de resultados:** Las partidas finalizadas se registran en Supabase.
* **Tabla de posiciones:** Muestra a los jugadores ordenados por cantidad de partidas ganadas.

---

## Reglas del juego

| Parámetro | Valor / Regla |
|---|---|
| **Tamaño del tablero** | 3 × 3 casillas |
| **Cantidad de jugadores** | 2 jugadores |
| **Símbolos** | X y O |
| **Turnos** | Los jugadores alternan turnos |
| **Victoria** | Completar una fila, columna o diagonal |
| **Empate** | Se ocupan las nueve casillas y nadie gana |
| **Puntaje** | Se suma una victoria al jugador ganador |
| **Tabla de posiciones** | Ordenada de más partidas ganadas a menos |

---

## Tecnologías y requisitos

* **Lenguaje de programación:** Java.
* **Entorno de desarrollo:** IntelliJ IDEA.
* **Base de datos y autenticación:** Supabase.
* **Patrón de acceso a datos:** DAO.
* **Principios de diseño:** SOLID.
* **Pruebas:** Pruebas unitarias desarrolladas con TDD.

---

## Uso del sistema

1. **Registro:** El usuario crea una cuenta con nombre de usuario y contraseña.
2. **Inicio de sesión:** El usuario ingresa a su cuenta.
3. **Partida:** Dos jugadores registrados juegan por turnos en el tablero.
4. **Resultado:** El sistema anuncia al ganador o indica que hubo empate.
5. **Guardado:** El resultado de la partida se almacena en Supabase.
6. **Tabla de posiciones:** Los usuarios consultan el ranking ordenado por partidas ganadas.


##  Autores y asesor:
@soyfelpo-Duvan Leon Johan Jimenez @vinnikam-Giovanni Briseño






# Requerimientos del Sistema de Tres en Línea

## 1. Introducción

El sistema de Tres en Línea permitirá que dos jugadores compitan en un tablero de 3 × 3. Los usuarios podrán registrarse e iniciar sesión. El sistema guardará las cuentas y los resultados de las partidas en Supabase, y mostrará una tabla de posiciones según las partidas ganadas.

## 2. Objetivo

Desarrollar en Java un juego de Tres en Línea para dos jugadores, con registro e inicio de sesión, resultados guardados en Supabase y una tabla de posiciones.

## 3. Requerimientos funcionales

| ID | Requerimiento | Prioridad |
|---|---|---|
| RF-01 | El sistema debe permitir que una persona registre una cuenta con nombre de usuario y contraseña. | Alta |
| RF-02 | El sistema debe guardar en Supabase la información de la cuenta de cada usuario. | Alta |
| RF-03 | El sistema debe permitir que un usuario inicie sesión con su nombre de usuario y contraseña. | Alta |
| RF-04 | El sistema debe asignar a cada jugador un símbolo: X u O. | Alta |
| RF-05 | El sistema debe determinar y mostrar al ganador cuando un jugador complete una fila, columna o diagonal. | Alta |
| RF-06 | El sistema debe determinar y mostrar un empate cuando se ocupen todas las casillas sin que haya ganador. | Alta |
| RF-07 | El sistema debe guardar en Supabase los resultados de las partidas finalizadas. | Alta |
| RF-08 | El sistema debe permitir iniciar una nueva partida. | Media |

## 4. Requerimientos no funcionales

| ID | Requerimiento | Prioridad |
|---|---|---|
| RNF-01 | El juego debe ser fácil de entender y utilizar. | Alta |
| RNF-02 | El sistema debe desarrollarse en Java y poder ejecutarse desde IntelliJ IDEA. | Alta |
| RNF-03 | Los datos de las cuentas y los resultados deben permanecer guardados al cerrar y volver a abrir el juego. | Alta |
| RNF-04 | Las contraseñas deben almacenarse de forma segura y no como texto visible. | Alta |
| RNF-05 | El sistema debe proteger las credenciales utilizadas para conectarse a Supabase. | Alta |

## 5. Alcance

El proyecto permitirá que usuarios registrados jueguen partidas locales de Tres en Línea. Guardará sus cuentas y resultados en Supabase, y mostrará una tabla de posiciones. No incluirá partidas en línea entre equipos distintos.