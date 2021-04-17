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