# Estrategia de Pruebas 
# Presupuesto 2 - semana 4

### [Enlace al video](https://uniandes-my.sharepoint.com/:v:/g/personal/g_romeron2_uniandes_edu_co/EVtX8IJ0aNZEnYF4hBTmZTABUInRgEmPcv2zP7Z9s7Uq0Q?e=TFQ0Y3)

### 1. Aplicación Bajo Pruebas 
1. **Nombre Aplicación:** Ghost
2. **Versión:** 3.41.1 
3. **Descripción:** Ghost es un CMS o lo que se conoce como un manejador de contenido para crear sitios web, específicamente para Blogs de contenido, construido principalmente en NodeJs.
4. **Funcionalidades Core:**

    | Funcionalidad | Descripción |
    |---|---|
    | Iniciar sesión | Permitir que un usuario inicie sesión con sus datos personales
    | Ver el sitio | Permite que un usuario navegue y revise las partes de la aplicación
    | Agregar post | Permite a un usuario crear un post y publicarlo
    | Ver post | Permite a un usuario leer un post deseado
    | Crear tags | Permite a un usuario crear etiquetas para clasificar el contenido
    | Crear página | Permite al usuario crear paginas para publicar contenido
    | Editar perfil | Permite la edicion de los datos del usuario
    | Cambiar password | Permite modificar la clave de acceso de un usuario
    | Invitar usuarios | Agregar usuarios a la aplicación con diferentes tipo de rol
    | Suspender usuario | Quitar la posibilidad a un usuario para que interactue con la apliación
    | Crear item de menú | Agregar un item de menú nuevo
    | Borrar item de menú | Borrar un item del menú
    | Cambiar idioma de la aplicación | Modificar el idioma de la aplicación

5. **Diagrama de Arquitectura:**
    | ![Diagrama_de_despliegue](https://user-images.githubusercontent.com/98790008/164915587-de8df788-cebd-4c1e-8914-ef428a5f631d.png)|
    | --- |
    | *Figura 1. Modelo de arquitectura de despliegue basados en la documentación de Ghost* | 

6. **Diagrama de Contexto:**
    | ![Diagrama_de_arquitectura](https://user-images.githubusercontent.com/98790008/164913152-61184d1a-16cb-4138-832c-503c96b6e6be.png) |
    | --- |
    | *Figura 2. Modelo de contexto extraido de la documentación de la arquitectura oficial de Ghost* | 

7. **Modelo de Datos:**

    | ![Diagrama_ER_ghost](https://user-images.githubusercontent.com/98790008/161458895-909353fa-d110-4c86-9365-f62def798aac.png) |
    | --- |
    | *Figura 3. Modelo de datos de la capa de persistencia de la aplicación Ghost* |
    

8. **Modelo de GUI:**

    https://github.com/gromeron/MISW-4103-Ghost-Auto-Test/wiki/Modelo-GUI  

### 2. Contexto de la estrategia de pruebas 

1. Objetivos: 

    Objetivo | Descripción
    :---: | ---
    1 | Validar el correcto funcionamiento de la aplicación bajo diferentes condiciones, secuencias de 	pasos y entornos de ejecución
    2 | Verificar la respuesta del sistema ante acciones no deseadas del usuario 
    3 | Verificar los mecanismos para prevenir errores 
    4 | Verificar el cubrimiento de pruebas de la aplicación 
    5 | Verificar el cumplimiento de las especificaciones del software 
    6 | Detectar fallas funcionales del sistema 
    7 | Detectar defectos de rendimiento del sistema 


2. Duración de la iteración de pruebas: 

    La presente estrategia de pruebas se realizará en 3 iteraciones con una duración total de 4 semanas, en las cuales se distribuirá el trabajo de la siguiente manera: 

    1. Primera Iteración:

        Tendrá una duración de 1 semana y se realizarán pruebas de reconocimiento automatizadas por parte del ingeniero de pruebas interno (dado su conocimiento en la herramienta), en las cuales se documentará el funcionamiento de cada una de las funcionalidades listadas en el presente documento y los escenarios bajo los cuales se presenten fallas en los frameworks Cypress y Ripuppet. Para los ingenieros de contratación externa, se dará una capacitación integral de las funcionalidades del software, dirigida por el líder de pruebas junto con el arquitecto y desarrolladores principales. 

    2. Segunda Iteración: 

        Tendrá una duración de 1 semana y contemplará la planeación y construcción de todas las pruebas automatizadas: pruebas exploratorias, pruebas tipo Monkey y pruebas de GUI. Lo anterior, haciendo uso de herramientas como Cypress y Puppeteer en todos los ambientes disponibles por la compañía desarrollo. Como resultado se espera obtener todos los escenarios de prueba listos para ejecutarse en el entorno virtual de AWS en la última iteración. 

    3. Tercera Iteración:

        Tendrá una duración de 2 semanas y contemplará la ejecución controlada del repertorio de pruebas diseñado y construido en la semana anterior. Se espera como resultado tener un reporte final con métricas de cobertura de código, bugs encontrados de acuerdo con la criticidad, fallas de integración y un comparativo de atributos de calidad relevantes en cada ambiente de desarrollo (pruebas, certificación y producción). 

3. Presupuesto de pruebas: 

    1. Recursos Humanos 

        Para la ejecución de esta estrategia de pruebas se contará con la participación de 3 ingenieros de 	pruebas automatizadas junior con experiencia de un año, cada uno de quienes dedicará en total 50 	horas a esta tarea, distribuidas en 10 horas semanales para cada uno de ellos.

        Recurso | Cantidad | Experiencia | Disponibilidad
        --- | --- | --- | ---
        Ingeniero de pruebas junior (interno) | 1 | Conocimiento de la aplicación y del negocio, manejo de pruebas manuales | 30 horas
        Ingeniero de pruebas (externo) | 2 | Experticia en automatización de pruebas | 30 horas cada uno
        Ingeniero senior líder (externo) | 1 | Experticia en ejecución de planes de pruebas y liderazgo de equipos de QA | 20 horas 

    2. Recursos Computacionales 

        Recurso | Cantidad
        --- | :---:
        Dispositivos móviles iOS | 3 
        Dispositivos móviles android | 3
        Laptop | 4 
        Máquinas virtuales | 400 horas máquina/AWS cloud 



    3. Recursos Económicos para la contratación de servicios/personal: 

        RECURSO / PERSONAL | CANTIDAD | VR. HORA | HORAS DEDICADAS | VR. TOTAL
        --- | :---: | :---: | :---: | :---:
        Ingeniero automatizador junior | 3 | 25 USD | 50 | 3750 USD
        Servicio AWS | 2 | 0,3 USD | 100 | 60 USD

        Recurso | Cantidad
        --- | :---:
        Contratación externa de ingenieros de pruebas | $300 usd ($5 usd / hora hombre)
        Contratación externa de ingeniero líder | $200 usd ($6.66 usd / hora hombre) 

 

 


4. TNT (Técnicas, Niveles y Tipos) de pruebas: 

    De acuerdo con los objetivos esta estrategia y con el enfoque que se le quiere dar, las técnicas, 	niveles y tipos de pruebas a implementar serán los siguientes: 

    Técnica | Nivel | Tipo | Objetivo
    --- | --- | --- | :---:
    Reconocimiento | Sistema | Caja negra | 1 
    Exploratorias | Sistema | Negativas | 2
    Exploratorias | Sistema | Negativas | 3
    API de automatización | Unidad | Caja blanca | 4 
    Exploratorias | Sistema | Positivas | 5
    | Exploratorias | Sistema | Funcionales | 6 
    Exploratorias | Aceptación | No funcional | 7 
    

5. Distribución de Esfuerzo 

    La distribución de esfuerzo a utilizar es la siguiente: 

    Prueba | Recurso | Duración [horas] 
    --- | --- | ---
    Desarrollo monkey test | Ingenieros de pruebas (todos) | 5
    Desarrollo ripper | Ingenieros de pruebas (todos) | 10
    API de automatización | Ingenieros automatizadores | 12
    Capacitación | Ingenieros de pruebas (externos) | 16
    Exploratorias manuales | Ingenieros de pruebas (internos) | 8
    Exploratorias automatizadas | Ingenieros de pruebas (todos) | 24
    Ejecución odesarrollo exploración GUI | Ingenieros de pruebas (todos) | 15
    Exploratorias automatizadas | Servicio AWS | 300
    Monkey test | Servicio AWS | 70
    Exploración GUI | Servicio AWS |30