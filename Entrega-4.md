# Entrega 4

## Diagrama de Caso de Uso
![diagrama de arquitectura](https://github.com/FrutosGaston/home-poker-planning/blob/main/docs/usecase-4.png)

## Entrar a sala como invitado :recycle:

### Descripción
Un miembro de un equipo puede entrar a una sala ya existente, con conocimiento previo de su respectivo ID. Cada vez que un usuario entra a una sala, el resto de los integrantes pueden verlo en tiempo real.

### Cambios
Ahora ya no se entra a una sala a través del ID. Para hacerlo, algún usuario que esté dentro de la sala deberá obtener el link para compartir y enviarselo a quienes deseen ingresar, luego quien lo abra podrá llenar las opciones requeridas y entrar.
Ahora se puede elegir la opción de ser usuario espectador, lo que significa que no participará en las votaciones pero sí podrá verlas.


## Estimar tarea :recycle:

### Descripción
Un miembro de un equipo puede estimar tareas pertenecientes a una sala siempre y cuando se encuentre dentro de esta. Podrá realizar estimaciones sugeridas que serán mostradas una vez que todos hayan hecho lo propio, y también podrá señalar cuál es la estimación final para esa tarea. Cada vez que un usuario estima una tarea (ya sea sugerida o final), el resto de los integrantes pueden verlo en tiempo real. Se elige el valor de la estimación a través de las cartas pertenecientes al mazo usado por esa sala.
Podemos ver a los usuarios alrededor de una mesa virtual, en la cual se verán las cartas seleccionadas por cada uno de ellos. Cuando todos votaron, se voltearán esas cartas para ver los resultados. 
La selección de cartas se realiza a través de un "dock" ubicado en la parte inferior de la pantalla.

### Cambios
Ahora se puede cambiar la selección de una carta tantas veces como se quiera, antes de que termine la ronda de estimaciones.
Ahora está la opción de voltear las cartas en cualquier momento. Esto volteará las cartas para todos los integrantes y dará por finalizada la ronda actual.
Ahora, al finalizar cada ronda, se mostrarán métricas sobre los votos efectuados en la misma: Por cada carta votada, la cantidad y porcentaje de votos totales. 

## Crear sala :recycle:

### Descripción
Un miembro de un equipo podrá crear una sala nueva con un título y una descripción. Se elige un mazo con de cartas con el que se votarán las tareas de esa sala.

### Cambios
Ahora al crear una sala, se le asignará una tarea por default con el mismo título que la misma.
