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