# Arquitectura

## Diagrama
![diagrama de arquitectura](https://github.com/FrutosGaston/home-poker-planning/blob/main/docs/arch.jpg)

## Backend
En el Backend se utiliza el modelo de Arquitectura Hexagonal (Puertos y Adaptadores) debido a la prolijidad, constancia y desacoplamiento que nos facilita y garantiza.
Las tecnologias aplicadas son:
* Java: como lenguaje principal.
* Spring Boot: como framework principal.
* JDBC: como herramienta de comunicacion con la base de datos.
* JUnit: como herramienta de testing unitario.
* ArchUnit: como herramienta para testing de arquitectura.

### Estructura de paquetes

Se definió la siguiente taxonomía de paquetes:

   * **application:** Encapsula toda la lógica de negocio y el modelo del dominio.
        * **domain:** Contiene entidades del dominio. Representa el nucleo de toda la aplicación.
        * **usescases:** Abstracción de los casos de uso del sistema. Contiene además la definición de los puertos y excepciones.
   * **adapters:** Representa la capa de adaptadores (como su nombre indica) que se conectarán en los puertos expuestos por el sistema
   * **config:** Capa transversal a toda la aplicación que contendrá las distintas configuraciones y aspectos del bff.
        
![alt text](https://github.com/FrutosGaston/home-poker-planning/blob/main/docs/packages.png)


## Frontend
En el Frontend se desarrolla con una arquitectura basada en el patron MVC. 
La aplicación cuenta con Internacionalización integrada en los idiomas español e inglés.
Las tecnologias empleadas son:
* TypeScript: como lenguaje principal.
* Angular 11: como framework principal.
* HTML: como lenguaje de maquetado.
* SCSS: como lenguaje de estilos.
* Material Design: como herramienta de normativa de estilos.
* Jasmine: como herramienta de testing unitario.