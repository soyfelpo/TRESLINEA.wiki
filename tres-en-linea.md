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






