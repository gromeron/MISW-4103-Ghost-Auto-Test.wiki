## Cambios requeridos para la ejecución de pruebas E2E en la versión de Ghost 4.44.0

### Funcionalidad Iniciar Sesión  

Cypress: 

Al correr las pruebas de la funcionalidad “iniciar sesión” en cypress en la nueva versión Ghost 4.44.0 nos arrojó error que no encontró el botón de iniciar sesión puesto tenía una clase diferente. 
![image](https://user-images.githubusercontent.com/98658683/168519134-960b8e45-7a73-4637-92c9-15abf004ad89.png)

También ajustamos que la página principal pasa de ser ghost/#/site a ghost/#/dashboard. 

Kraken: 

### Funcionalidad Crear Post 

Cypress: 

Al correr las pruebas de la funcionalidad en la nueva versión Ghost 4.44.0 nos arrojó error que no encontró el botón de “publish” puesto tenía una clase diferente. 
![image](https://user-images.githubusercontent.com/98658683/168519227-a75c059c-817e-4e69-9902-5889650c5425.png)


En esta nueva versión hay una nueva ventana de confirmación de post que no se contemplaba en la anterior versión 3.41.1 
![image](https://user-images.githubusercontent.com/98658683/168519283-7d6bd016-ee85-48f6-85a1-cd9a5692a843.png)


Se cambia la clase del botón de ajustes del post 
![image](https://user-images.githubusercontent.com/98658683/168519327-b4ae56d0-eb98-4c83-b1be-1100f9af652a.png)

### Funcionalidad “Crear pagina” 

Cypress: 

No se encontró diferencias, las pruebas se ejecutaron completamente exitosas. 

### Funcionalidad “Crear tag” 


Funcionalidad “Actualizar perfil” 

Cypress: 

-En esta nueva versión de ghost no se encuentra el menú llamado “staff” 
![image](https://user-images.githubusercontent.com/98658683/168519370-926895e4-3e28-4d54-9055-6a5e35e46c0d.png)

-El botón de guardar cambios (nombre, email) cambia de clase  

![image](https://user-images.githubusercontent.com/98658683/168519416-f7c1a76f-0100-4e85-b895-4c49d1a6e65a.png)
