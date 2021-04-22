# Prueba de Concepto

## Diagrama de Caso de Uso
![diagrama de arquitectura](https://github.com/FrutosGaston/home-poker-planning/blob/main/docs/usecase-0.png)

## Entrar a sala como invitado

### Descripcion
Un miembro de un equipo puede entrar a una sala ya existente, con conocimiento previo de su respectivo ID.

### Implementacion

![diagrama de arquitectura](https://github.com/FrutosGaston/home-poker-planning/blob/main/docs/arch.jpg)

#### Frontend
El usuario se encontrará con un formulario en la home indicándole que desde allí podrá entrar a una sala, este formulario es la esencia del componente `GuestLoginComponent`.

🔷 **GuestLoginComponent:** 
Al completar el formulario con un `nombre` y `ID de sala` y presionar en `Enviar`, el componente estará escuchando ese evento para luego enviar los datos al servicio `GuestUserService`.

🔷 **GuestUserService:** Este último hará un llamado HTTP `POST` al servidor backend al path `/api/v1/guest-users/`, enviándole los datos que ingresó el usuario.

🔷 **GuestLoginComponent:** El componente estará esperando recibir una respuesta por parte del servidor. Al recibir una respuesta positiva (HTTP 200), procederemos a redirigir al usuario hacia la sala.
En caso de error, se mostrará un mensaje con el mismo.

#### Backend

🔷 **GuestUserControllerAdapter:** Esta clase está encargada de escuchar los llamados a todos los métodos dentro del path `/api/v1/guest-users/`. Lo que hará en este flujo es transformar leer los datos recibidos y mapearlos a un objeto de la clase `GuestUserRest`.
Luego, le pedirá a ese objeto que se transforme a uno de dominio, `GuestUser`. Con esto ya tiene todo lo necesario para pasar al próximo nivel que es la capa de aplicación, lo hará pidiéndole al comando `CreateGuestUserCommand` que se ejecute.
Una vez que este responda con el id del nuevo usuario, se le devolverá al frontend.

🔷 **CreateGuestUserCommand:** Este es un puerto que delegará su implementación al caso de uso `CreateGuestUserCommand`.

🔷 **GuestUserControllerAdapter:** Este objeto de la capa de aplicación no tiene ninguna lógica más que pedirle al repositorio `GuestUserRepository` que cree al correspondiente usuario invitado.

🔷 **GuestUserRepository:** Este es un puerto que delegará su implementación al adaptador `GuestUserJDBCAdapter`.

🔷 **GuestUserJDBCAdapter:** Este es el adaptador encargado de comunicarse con la base de datos. Se encargará de crear la query correspondiente a la creación de un elemento para la tabla `guest_user`, ejecutarla y devolver el `id` del usuario creado.

