# Table of Contents
1. [Objetivo del proyecto](#objetivo-del-proyecto)
2. [Wireframe](#wireframe)
3. [Pasos](#pasos)
    1. [FRONT END](#font-end)
4. [Cheat Sheets de markdown ](#cheat-sheets-de-markdown )

# Objetivo del proyecto:
* Hacer un portfolio con el siguiente stack:

![imagen](https://user-images.githubusercontent.com/22969039/174909253-7f065154-1db0-4eab-a240-76984f3d02aa.png)
Otro stack sugerido:
<img width="535" height="300" alt="imagen" src="https://github.com/user-attachments/assets/2bbf695f-cdc8-4e76-af8a-17514a9010cf" />

# Wireframe
Plantilla modelo del portfolio a construir:

<img width="520" height="586" alt="Plantilla - modelo de portfolio" src="https://github.com/user-attachments/assets/4dd8f17f-2d0e-43dd-bd0b-5ab801d9e7bc" />

# Pasos
Pasos que seguí para hacer el TP final integrador de Argentina Programa:

1) creé un repositorio "portfolio-BackEnd" para poner cosas del backend, y otro "portfolio-FrontEnd" para poner las cosas del frontend
2) los inicialicé como GitFlow con Gitkraken para seguir ese esquema de git, que es el recomendado.

## FRONT END
3) Instalo VSC y las siguientes extensiones: Angular Language Service, Live Server, Prettier, Tabnine, vscode-icons
4) Instalo ANGULAR.JS para el FRONTEND, y para esto:
 - 3.a) instalo Node.js para usar las herramientas CLI y NPM, etc
 - 3.b) instalo NPM, instalo CLI
4) creo el proyecto de Angular en la carpeta del proyecto portfolio-FrontEnd: 
- ng new nombre-del-proyecto
- cd /portfolio-FrontEnd
- ng server
- http://localhost:4200/
5) Creo el componente HEADER: ng create component components/header, el logo, el banner y el de social media
6) instalo bootstrap en el proyecto de angular, como dice en esta web https://fbellod.medium.com/como-integrar-el-framework-bootstrap-en-un-proyecto-angular-a5d53fa79e03
7) creo los componentes acerca de mi, experiencia laboral y educación
8) hago el componente de hard and soft skills:
 8.a) instalo librería de las barras de progreso circular: https://bootsoon.github.io/ng-circle-progress/
9) creo los componentes de proyectos y el footer.

## BACK END

Se ve la arquitectura REST y métodos HTTP GET y POST: Se da de alta un Servidor Web (p.ejemplo Tomcat) y se crean las JSP(formularios web) -> SERVLETS (doPost y doGet) -> Controladora Lógica (con las clases de entidades)-> JPA Controladora Persistencia (con las entidades de la BDD)

10) Inicio el proyecto en SPRINGBOOT: start.spring.io
![imagen](https://user-images.githubusercontent.com/22969039/174911370-0d120055-30d1-4306-8104-0772a1c02291.png)

11) initzializer me generó un zip que descomprimí en la carpeta de portfolio-backend
12) instalo el Apache Netbeans para programar en java y abro el proyecto portfolio-backend en netbeans
13) configuro el DataSource como dice la web https://www.baeldung.com/spring-boot-failed-to-configure-data-source y ejecuto la aplicación "portfolioAplication.java" que se levanta en localhost:8080

## DATABASE

14) Creé la base de datos con MySQL Workbench, instalé MySQL Server y le puse user root y password domingo a la conexión. Puse el esquema de la base en la carpeta DB del repositorio portfolio-backend
15) en netbeans creé las clases entidades automáticamente mas o menos como se indica en este video, pero desde netbeans: hhttps://acodigo.blogspot.com/2017/03/generar-entidades-jpa-con-netbeans.html, tuve que instalar el driver Connector/J de MySQL con el instalador de MySQL community, y agregar la dependencia de Spring Data JPA

## JAVA BACKEND SPRINGBOOT

16) en netbeans Creé las entidades(model) -> repositorio(DAO) -> interface(DTO) -> servicio -> Controlador   --->frontend para la entidad Persona. Las entidades del módulo entity las creé como dice el punto (15), me ayudé con este tutorial que explica bien el modelo MVC con JPA HIBERNATE y SPRINGBOOT: https://www.youtube.com/playlist?list=PLnNbmcjjevxuNQQWvYETKQx3CoyVf3ezc
17) hice algunos endponits para Persona
18) probé los endpoints con Postman

## FRONTEND - LOGIN CON JWT

19) creé dos componentes nuevos en el front: uno login con un formulario, y otro portfolio con todas las las otras etiquetas del portfolio
20) hice routing con app-routing module
21) Agregué botón Login en portfolio y función login() para redirigir al login

## BACKEND- LOGIN CON JWT

21) sigo las instrucciones de acá https://medium.com/geekculture/implementing-json-web-token-jwt-authentication-using-spring-security-detailed-walkthrough-1ac480a8d970 para hacer el login. 


21) agrego dependencias en netbeans en pom.xml: spring-boot-starter-security y jsonwebtoken support for JVM. Lugar para buscar dependencias maven https://mvnrepository.com/ 


# Cheat Sheets de markdown 
* https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet
