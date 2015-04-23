## Mesa (` Table `)

- Id (` id `)
- Disponibilidad (` avaiable `)
- Tiempo de ocupación (` occupation_time `)
- Capacidad (` capacity `)

## Cliente (` Client `)

- Id (` id `)
- DNI (` dni `)
- Ruc (` ruc `)
- Nombre (` name `)
- Dirección (` address `)

## Reserva (` Reservation `)

- Id (` id `)
- Mesas (` tables `)
- Cliente (` client `)
- Fecha (` date `)
- Tiempo estimando (` estimated_time `)

## Ítem Orden (` OrderItem `)

- Id (` id `)
- Ítem carta (` menu_item `)
- Observaciones (` observations `)

## Orden (` Order `)

- Id (` id `)
- Fecha (` date `)
- Items de ordenes (` orderItems `)
- Encargado de la mesa (` employee `)
- Mesa (` table `)

## Empleado (` Employee `)

- Id (` id `)
- Nombre (` name `)
- DNI (` dni `)

## Tienda (` Store `)

- Id (` id `)
- Dirección (` address `)
- Gerente (` manager `)