## Mesas

### Repositorio Reserva  (` ReservationRepository `)

- ` getReservationForTableNow(Table table, DateTime now) ` 

Retorna las reservaciones asociadas a la mesa ` table ` que estén dentro del rango de la fecha ` now ` una hora antes y una hora después. Esta función es utilizada por ` getAvailableTables(DateTime now) ` del repositorio Mesa ` TableRepository ` para listar todas las mesas disponibles.

### Repositorio Mesa  (` TableRepository `)

- ` getAvailableTables(DateTime now) `

Retorna un array con mesas disponibles para su ocupación.