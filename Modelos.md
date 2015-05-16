
#	Restaurante

## 1. Caja

### Cliente (` Client `)

- Id (` id `)
- DNI (` dni `)
- Ruc (` ruc `)
- Nombre (` name `)
- Dirección (` address `)

### Empleado (` Employee `)

- Id (` id `)
- Nombre (` name `)
- DNI (` dni `)


## 2. Mesas

### Item de Menu  (` MenuItem `)

- Id  (` id `)
- Nombre  (` name `)
- Disponible  (` available `)
- Precio  (` price `)

### Orden (` Order `)

- Id (` id `)
- Fecha (` date `)
- Activa (` active `)
- Items de órdenes (` orderItems `)
- Encargado de la mesa (` employee `)
- Mesa (` table `)

### Ítem de Orden (` OrderItem `)

- Id (` id `)
- Ítem carta (` menu_item `)
- Observaciones (` observations `)

### Reserva (` Reservation `)

- Id (` id `)
- Mesas (` tables `)
- Cliente (` client `)
- Tiempo estimando de llegada (` estimatedArrivalTime `)

### Tienda (` Store `)

- Id (` id `)
- Dirección (` address `)
- Gerente (` manager `)

### Mesa (` Table `)

- Id (` id `)
- Disponibilidad (` available `)
- Tiempo de ocupación (` occupationTime `)
- Capacidad (` capacity `)