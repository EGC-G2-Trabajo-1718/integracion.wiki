# Arquitectura provisional
El sistema desplegado se basa en la filosofía de los microservicios. La mayoría de los subsistemas a implementar expondrán una API REST e interacturán con la base de datos.

## Base de datos
Existirá un contenedor con un SGBD (Sistema Gestor de Base de Datos). Para los subsistemas que lo requieran se creará una base de datos. Los equipos deberán definir los modelos de datos necesarios para el funcionamiento de sus subsistemas.

## APIs
Cada equipo deberá exponer una API REST para realizar distintas operaciones. Las APIs serán consumidas por un portal web y por el bot de cabina de telegram. Las APIs pueden ser progamadas en el entorno de preferencia de cada equipo.

## Portal web
El objetivo del portal web es consumir las APIs creadas por los equipos y presentar los datos siguiendo un estilo definido. Los equipos dedicados a la visualización de datos y el equipo de arquitectura/integración se encargarán de mantener el portal. **Se deben acordar las herramientas a utilizar para desarrollar este módulo**. Otra responsabilidad de los equipos que crean las APIs será definir plantillas HTML que puedan ser incluidas en el portal.

## Diagrama
![](https://lh5.googleusercontent.com/-P5NCrUooecAAmXYfBmZ-BaagfvBSJlDfmPv4RePU9G3wtVehMvBCTCnthkxDdoVw3kQL5yFoAmI2TAk_J70=w1920-h962)