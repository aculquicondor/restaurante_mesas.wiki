
#	Restaurante

- A continuación enumeraremos los campos por los cuales estaremos agrupando las distintas entidades que se trabajaran durante el desarrollo del proyecto.
- Dentro de los campos estaremos listando las distintas tablas (Entidades) dentro de los cuales listaremos los atributos que contienen cada una, además los campos sombreados señalaran la forma de como están implementadas en nuestro proyecto.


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
- Disponible  (` availble `)
- Precio  (` price `)

### Orden (` Order `)

- Id (` id `)
- Fecha (` date `)
- Items de ordenes (` orderItems `)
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
- Fecha (` date `)
- Tiempo estimando (` estimated_time `)

### Tienda (` Store `)

- Id (` id `)
- Dirección (` address `)
- Gerente (` manager `)

### Mesa (` Table `)

- Id (` id `)
- Disponibilidad (` avaiable `)
- Tiempo de ocupación (` occupation_time `)
- Capacidad (` capacity `)