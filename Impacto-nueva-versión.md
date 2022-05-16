## Cambios requeridos para la ejecución de pruebas E2E en la versión de Ghost 4.44.0

### Funcionalidad Iniciar Sesión  

Cypress: 

Al correr las pruebas de la funcionalidad “iniciar sesión” en cypress en la nueva versión Ghost 4.44.0 nos arrojó error que no encontró el botón de iniciar sesión puesto tenía una clase diferente. 

También ajustamos que la página principal pasa de ser ghost/#/site a ghost/#/dashboard. 

Kraken: 

### Funcionalidad Crear Post 

Cypress: 

Al correr las pruebas de la funcionalidad en la nueva versión Ghost 4.44.0 nos arrojó error que no encontró el botón de “publish” puesto tenía una clase diferente. 

En esta nueva versión hay una nueva ventana de confirmación de post que no se contemplaba en la anterior versión 3.41.1 

Se cambia la clase del botón de ajustes del post 

### Funcionalidad “Crear pagina” 

Cypress: 

No se encontró diferencias, las pruebas se ejecutaron completamente exitosas. 

### Funcionalidad “Crear tag” 


Funcionalidad “Actualizar perfil” 

Cypress: 

-En esta nueva versión de ghost no se encuentra el menú llamado “staff” 

-El botón de guardar cambios (nombre, email) cambia de clase  
