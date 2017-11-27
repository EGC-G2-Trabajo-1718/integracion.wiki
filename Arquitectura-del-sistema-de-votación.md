# Arquitectura provisional
El sistema desplegado se basa en la filosofía de los microservicios. La mayoría de los subsistemas a implementar expondrán una API REST e interacturán con la base de datos.

Los microservices es una tecnoligía que esta de moda en la industria software, muchas empresas adoptan esta arquitectura por varias razoes que vamos a detallar en los siguientes apartados .

La arquitectura orientada a microservicios desde una vista arquitectural es una representacion ligera de un SOA(Service Oriented Architecture) donde cada servicio es enfocado hacia una unica cosa . Un sistema que usa microservicios como su estilo arquitectónico principal es un sistema distribuido de un - nº muy probablemente grande -  numero de microservicios colaboradose entre si. Los benificios de este estilo : 
* Cada modulo es independiente lo que resulta que puede ser programado con cualquier lenguaje .
* Cada modulo puede tener su propoia base de datos .
* Cada equipo es responsable del modulo que ha desarrollado .
* Los modulos comunican entre ellos a traves de una API .
* Cada modulo se puede despleguar independamente .

Por las razones detallados en el apartado anterior hemos adoptado la arquitectura de microservices, debido al numero elevado de alumnos , la diversidad de las funcionalidades y por otro lado que el sistema sea facil de mantener y reemplazar .

## Base de datos
Existirá un contenedor con un SGBD (Sistema Gestor de Base de Datos). Para los subsistemas que lo requieran se creará una base de datos. Los equipos deberán definir los modelos de datos necesarios para el funcionamiento de sus subsistemas.

## APIs
Cada equipo deberá exponer una API REST para realizar distintas operaciones. Las APIs serán consumidas por un portal web y por el bot de cabina de telegram. Las APIs pueden ser progamadas en el entorno de preferencia de cada equipo.

## Portal web
El objetivo del portal web es consumir las APIs creadas por los equipos y presentar los datos siguiendo un estilo definido. Los equipos dedicados a la visualización de datos y el equipo de arquitectura/integración se encargarán de mantener el portal. **Se deben acordar las herramientas a utilizar para desarrollar este módulo**. Otra responsabilidad de los equipos que crean las APIs será definir plantillas HTML que puedan ser incluidas en el portal.

## Diagrama
[Enlace al diagrama](https://drive.google.com/open?id=1xuGd75eMuzobXUYjB8PIAKtxn5wrmfqS)