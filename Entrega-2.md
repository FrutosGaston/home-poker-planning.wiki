# Entrega 2

## Diagrama de Caso de Uso
![diagrama de arquitectura](https://github.com/FrutosGaston/home-poker-planning/blob/main/docs/usecase-2.png)

## Seleccionar tarea a estimar :recycle:

### Descripción
Un miembro de una sala puede seleccionar una tarea perteneciente a esa sala para ser estimada.

### Cambios
Ahora cada vez que un usuario selecciona una tarea, esta pasa a ser la activa en tiempo real para todos los usuarios pertenecientes a la sala.

## Estimar tarea :recycle:

### Descripción
Un miembro de un equipo puede estimar tareas pertenecientes a una sala siempre y cuando se encuentre dentro de esta. Podrá realizar estimaciones sugeridas que serán mostradas una vez que todos hayan hecho lo propio, y también podrá señalar cuál es la estimación final para esa tarea. Cada vez que un usuario estima una tarea (ya sea sugerida o final), el resto de los integrantes pueden verlo en tiempo real.

### Cambios
Ahora se elige el valor de la estimación a través de las cartas pertenecientes al mazo usado por esa sala.

## Crear sala :recycle:

### Descripción
Un miembro de un equipo podrá crear una sala nueva con un título y una descripción.

### Cambios
Ahora se elige un mazo con de cartas con el que se votarán las tareas de esa sala.


## Crear tarea :heavy_plus_sign:

### Descripción
Un integrante de una sala podrá crear una nueva tarea para estimar, asociada a la sala actual.