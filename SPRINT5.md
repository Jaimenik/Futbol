# Sprint 5 · JugadorPosición

`jugadorposicion` es la tabla N:M entre jugadores y posiciones: cada fila dice "este jugador juega en esta posición".
Sus dos padres son `Jugador` y `Posicion` y no admite repetidos (índice único `JugadorID + PosicionID`).

## 1. ZoomJugador

- Botón **Editar posiciones**, que navega a `oSelectJugadorPosicion`. Como `Jugador` es padre de `JugadorPosicion`
  (el Main_DD de la vista nueva), la navegación es **nfFromParent**: la vista llega restringida a ese jugador.
- Debajo, una **WebList con las posiciones del jugador**. La vista tiene un DDO de `JugadorPosicion` con
  `DDO_Server` = Jugador y Posicion y `Constrain_File` = Jugador; la lista usa ese DDO y enseña `Posicion.Nombre`.
  Al volver de editar, `OnNavigateBack` del botón refresca la lista (`GridRefresh`).

## 2. SelectJugadorPosicion (`AppSrc/SelectJugadorPosicion.wo`)

| Elemento | Cómo está hecho |
|---|---|
| Lista con **todas** las posiciones (izquierda) | `cWebList` sobre un DDO de Posicion **independiente** (`oTodas_DD`), sin relación con los demás: moverse por ella no cambia las posiciones del jugador |
| Lista con **las del jugador** (derecha) | `cWebList` sobre `oJugadorPosicion_DD` (restringido al jugador) |
| Botón **Añadir** | toma la posición elegida a la izquierda, comprueba que el jugador no la tenga ya, limpia el DDO de JugadorPosicion, le pone sus dos padres (`FindByRowId` del jugador y de la posición) y guarda (`Request_Save`) |
| Botón **Quitar** | borra la fila elegida a la derecha (`Request_Delete` del DDO de JugadorPosicion) |

### Lo que aprendimos al probarlo

La primera versión no guardaba: *"Can't Save. File 3 (Equipo) required"*. Para guardar en un DD, la estructura de
DDOs tiene que incluir **todos sus padres hacia arriba**: JugadorPosicion → Jugador → Equipo → Liga. Aunque la vista
no enseñe nada de Equipo ni Liga, sus DDOs tienen que estar. Con la estructura completa, añadir y quitar funcionan
(comprobado con Courtois → Portero: se crea la fila con `JugadorID=1`, `PosicionID=1` y se borra).

## Cómo comprobarlo

1. **Jugadores → Courtois**: debajo de los botones sale "Sin posiciones asignadas".
2. **Editar posiciones**: a la izquierda las 6 posiciones; elige **Portero → Añadir al jugador**. Aparece a la derecha.
3. Vuelve a añadir Portero: "El jugador ya tiene esa posición".
4. Elige Portero a la derecha → **Quitar posición**: desaparece.
5. Añade alguna, vuelve atrás: la ficha de Courtois ya la muestra en su lista.
