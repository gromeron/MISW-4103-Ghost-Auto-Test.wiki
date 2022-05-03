# Estrategia de Pruebas 
# Presupuesto 1 - Semana 4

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
    8 | Probar el funcionamiento en diferentes tipos de navegador 
    9 | Encontrar la mayor cantidad posible de bugs 


2. Duración de la iteración de pruebas: 

    La presente estrategia de pruebas se realizará en 3 iteraciones con una duración total de 5 semanas, en las cuales se distribuirá el trabajo de la siguiente manera: 

    1. Primera Iteración:

        Tendrá una duración de 1 semana y se realizarán pruebas de reconocimiento automatizadas, en las cuales se documentará el funcionamiento de cada una de las funcionalidades listadas en el presente documento y los escenarios bajo los cuales se presenten fallas por los frameworks Cypress y Ripuppet. 

    2. Segunda Iteración: 

        Tendrá una duración de 2 semanas y contemplará la creación y ejecución de un repertorio de pruebas exploratorias automatizadas haciendo uso de herramientas como Cypress y Puppeteer en ambiente de desarrollo. Como resultado se espera obtener un consolidado de escenarios de prueba no considerados inicialmente y que generan errores. 

    3. Tercera Iteración:

        Tendrá una duración de 2 semanas y contemplará la creación y ejecución de un repertorio de pruebas exploratorias automatizadas haciendo uso de herramientas como Cypress y Puppeteer, pero ahora en ambiente de operación real (producción) con condiciones fluctuantes de conexión a internet, velocidad, recursos de máquina y número de peticiones por segundo. Como resultado se espera obtener un consolidado de escenarios de prueba no considerados inicialmente y que generan errores, así como condiciones ambientales que favorecen la ocurrencia de fallas.  También se espera obtener unas métricas de desempeño del sistema en ambiente de producción. 

3. Presupuesto de pruebas: 

    1. Recursos Humanos 

        Para la ejecución de esta estrategia de pruebas se contará con la participación de 3 ingenieros de 	pruebas automatizadas junior con experiencia de un año, cada uno de quienes dedicará en total 50 horas a esta tarea, distribuidas en 10 horas semanales para cada uno de ellos.

        Recurso | Cantidad | Experiencia [años] | Disponibilidad [horas]
        --- | --- | --- | ---
        Ingenieros de pruebas automatizadas junior | 3 | 1 | 50

    2. Recursos Computacionales 

        Para la ejecución de esta estrategia se contará con los siguientes recursos computacionales: 

        Todas las máquinas contarán con el siguiente software: Node 12.22.1, Cypress, Ghost 3.41.1

        Tipo de recurso | Cantidad | Horas dedicadas | Características
        --- | :---: | --- | ---
        Servidor AWS | 2 | 100 | Procesador Core i7 de 8 núcleos<br>16GB de memoria RAM<br>256GB de almacenamiento en disco<br>Sistema operativo Linux Ubuntu 20.04 LTS<br>Software: Node 12.22.1, Cypress, Ghost 3.41.1
        computadores de escritorio | 3 | 24/7 | Procesador Core i7<br>32GB de memoria RAM<br>256GB de almacenamiento en disco<br>Sistema operativo Windows<br>Software: Node 12.22.1, Cypress, Ghost 3.41.1

    3. Recursos Económicos para la contratación de servicios/personal: 

        RECURSO / PERSONAL | CANTIDAD | VR. HORA | HORAS DEDICADAS | VR. TOTAL
        --- | :---: | :---: | :---: | :---:
        Ingeniero automatizador junior | 3 | 25 USD | 50 | 3750 USD
        Servicio AWS | 2 | 0,3 USD | 100 | 60 USD 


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
    Exploración GUI | Sistema | Extremo a extremo | 8 
    Monkey test | Sistema | Caja negra | 9


5. Distribución de Esfuerzo 

    La distribución de esfuerzo a utilizar es la siguiente: 

    Prueba | Recurso | Duración [horas] 
    --- | --- | ---
    Monkey test | Servicio AWS | 15
    Ripper | Servicio AWS | 15
    API de automatización | Ingenieros automatizadores | 10
    Exploratorias manuales | Ingenieros automatizadores | 30
    Exploratorias automatizadas | Ingenieros automatizadores | 110
    Exploratorias automatizadas | Servicio AWS | 150
    Exploración GUI | Servicio AWS | 20