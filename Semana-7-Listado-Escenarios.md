### Escenarios Hassler:
```
### ESTRATEGIA DE GENERACIÓN DE DATOS #1: POOL DE DATOS A-PRIORI

1- Crear página con nombre y con descripción, verificar que página quedó en estado published.
2- Crear página programada con nombre y con descripción , verificar que página quedó en estado scheduled.
3- Crear página sin guardar con nombre y con descripción, verificar que página quedó en estado draft.
4- Crear página programada con nombre y con descripción, verificar que página quedó en estado scheduled, editar página-descripción y publicar (live now), verificar que quedó en estado published.
5- Crear página sin guardar con nombre y con descripción , verificar que página quedó en estado draft, editar página-descripción y publicar (live now), verificar que quedó en estado published.
6- Crear página sin guardar con nombre y con descripción , verificar que página quedó en estado draft, editar página-nombre y publicar (scheduled), verificar que quedó en estado scheduled.
7- Crear página con nombre y descripción, verificar que página quedó en estado published, editar página-nombre y publicar (scheduled), verificar que quedó en estado scheduled.
8- Crear página con nombre, descripción y con opción (+) Html Code, verificar que página quedó en estado published.
9- Crear página con nombre, descripción y con opción (+) Email, verificar que página quedó en estado published.
10- Crear página con nombre, descripción y con opción (+) Youtube (pegar link), verificar que página quedó en estado published.

### ESTRATEGIA DE GENERACIÓN DE DATOS #2: POOL DE DATOS (PSEUDO) ALEATORIO DINÁMICO)

11- Crear página programada con nombre, descripción y con la fecha predeterminada, verificar que página quedó en estado scheduled y después editar misma página con fecha publicación x días después de la fecha original, verificar que página quedó en estado scheduled.
12- Crear página con nombre, descripción y con tags, verificar que página quedó en estado published.
13- Crear página con nombre, descripción y con page-URL, verificar que página quedó en estado published.
14- Crear página con nombre, descripción y con opcion "feature this page", verificar que página quedó en estado published.
15- Crear página con nombre, descripción y con Excerpt, verificar que página quedó en estado published.

### ESTRATEGIA DE GENERACIÓN DE DATOS #3: DATOS ALEATORIOS

16- Crear pagina con nombre y descripción, verificar que página quedó en estado published; editar página y añadir tags. verificar página en estado published.
17- Crear pagina con nombre y descripción, verificar que página quedó en estado published; editar página y añadir page-URL,  verificar que página quedó en estado published.
18- Crear pagina con nombre y descripción; sin opcion "feature this page", verificar que página quedó en estado published; editar página y añadir opción "feature this page".
19- Crear pagina con nombre y descripción, verificar que página quedó en estado published; editar página y añadir Excerpt, verificar que página quedó en estado published.
20- Crear página con nombre y descripción, verificar que página quedó en estado published; con fecha actual y después editar misma página con fecha publicación x meses después, verificar que queda en estado scheduled.
21- Crear página con nombre y descripción, verificar que página quedó en estado published; con fecha actual y después editar misma página con fecha publicación x años después, verificar que queda en estado scheduled.
22- Crear página con nombre y descripción con datos de twitter, verificar que página quedó en estado published.
23- Crear página con nombre y descripción con datos de meta data, verificar que página quedó en estado published.
24- Crear página con nombre y descripción, verificar que página quedó en estado published; y borrar página recién creada. verificar que no está la pagina en la lista.
25- Crear página con nombre y descripción, verificar que página quedó en estado published; filtrar páginas por filtro de autores (escoger ultima opción)
26- Crear página con nombre y descripción, verificar que página quedó en estado published; filtrar páginas por filtro de tipo (escoger ultima opción)
27- Crear página con nombre y descripción, verificar que página quedó en estado published; Filtrar páginas por filtro de tags (escoger ultima opción)
28- Crear página sin guardar con nombre y descripción, verificar que página quedó en estado draft; Filtrar páginas por filtro de pages(escoger opción draft pages y verificar que está en la lista)
29- Crear página programada con nombre y descripción, verificar que página quedó en estado scheduled; Filtrar páginas por filtro de pages(escoger opción scheduled pages y verificar que está en la lista)
30- Crear página con nombre y descripción, verificar que página quedó en estado published; Ordenar páginas (escoger ultima opción).

```
### Escenarios Gustavo:
#### ESTRATEGIA DE GENERACIÓN DE DATOS #1 APLICADOS DEL 31 AL 36 Y 38
```
31- Crear tag con nombre y después filtrar por tags públicos
32- Crear tag con nombre y después filtrar por tags internos
33- Crear tag solo con descripción y verificar si produce error
34- Buscar último tag creado mediante la opción de búsqueda global
35- Crear tag: sin nombre y sin descripcion
36- Crear tag: con nombre y sin descripcion
37- Crear tag: solo con slug
38- Crear tag con nombre y con descripción
39- Crear tag con nombre y descripción; editar tag recién creado sin nombre y sin descripción
40- Crear tag con nombre y descripción; editar tag recién creado con nombre y sin descripción
41- Crear tag con nombre y descripción; editar tag recién creado sin nombre y con descripción
42- Crear tag con color RGB aleatorio
43- Crear tag con color RGB aleatorio y slug con caracteres especiales
44- Crear tag con Tag Image
45- Crear tag con Descripción de mas de 500 caracteres
46- Crear tag con color RGB de mas de 6 caracteres
47- Crear tag con todos los datos principales y Título de Metadata de mas de 70 caracteres
48- Crear tag con todos los datos principales y Título de Metadata de 70 caracteres
49- Crear tag con todos los datos principales y Descripción de Metadata de mas de 156 caracteres
50- Crear tag con todos los datos principales y Descripción de Metadata de 156 caracteres
51- Crear tag con todos los datos principales y Canonical URL de Metadata inválida
52- Crear tag con todos los datos principales y Canonical URL de Metadata válida
53- Crear tag con todos los datos principales y Tarjeta de Twitter con Título de twitter de mas de 70 caracteres
54- Crear tag con todos los datos principales y Tarjeta de Twitter con Título de twitter de 70 caracteres
55- Crear tag con todos los datos principales y Tarjeta de Twitter con Descripción de twitter de mas de 156 caracteres
56- Crear tag con todos los datos principales y Tarjeta de Twitter con Descripción de Twitter de 156 caracteres
57- Crear tag con todos los datos principales y Tarjeta de Facebook con Título de Facebook de mas de 70 caracteres
58- Crear tag con todos los datos principales y Tarjeta de Facebook con Título de Facebook de 70 caracteres
59- Crear tag con todos los datos principales y Tarjeta de Facebook con Descripción de Facebook de mas de 156 caracteres
60- Crear tag con todos los datos principales y Tarjeta de Facebook con Descripción de Facebook con 156 caracteres
```
### Escenarios Alba:
```
# Estrategia generación de datos aleatorios:

61	Usuario logueado - Crear post con título - Publicar - Verificar publicación
62	Usuario logueado - Crear post con título y cuerpo - Retornar sin publicar - Verificar que el post este guardado y esté en estado draft
63	Usuario logueado - Crear post con título y cuerpo - Retornar sin publicar - Verificar que el post este guardado y esté en estado draft - Volver a abrir - Publicar - Verificar que este en estado publicado
64	Usuario logueado - Crear post con título y cuerpo - Publicar - Verificar que este en estado publicado - Abrir post recien creado - Borrar post - Verificar que el post haya sido borrado
65	Usuario logueado - crear post con título y cuerpo - cambiar el cuerpo - verificar que la edición sea exitosa
66	Usuario logueado - crear post con título y cuerpo - cambiar el título - verificar que la edición sea exitosa
67	Crear un post en estado draft – ir a listado de posts en estado draft – elegir el post recientemente creado- programar la publicación para una fecha futura – Verificar que aparece en el listado de posts programados
68	Crear nuevo post – escribir párrafo – el número de palabras de la descripción debe corresponder con el número de palabras escritas
69	Crear post con url – ir a la lista de posts – verificar que al dar clic se dirige a la url especificada
70	Ir al post creado con url – modificar url – verificar que el cambio se conserva
71	Crear post – asociarle un tag  - publicar – verificar que el post contenga el tag
72	Crear post con excerpt  - publicar – verificar que el post contenga el excerpt

# Estrategia generación de datos a priori:

73	Crear post con excerpt- Ir al post creado con excerpt – modificar el excerpt – verificar el cambio
74	Crear post – agregarle inyección de código en el header  - publicar – verificar que el post contenga el header
75	Crear post sin título - verificar que se guarda con título '(Untitled)'
76	Crear post - publicarlo - verificar que está en lista de posts publicados -  despublicarlo - verificar que aparece en la lista de posts en estado Draft

#Estrategia generación de datos aleatorios:

77	Crear post  - programarlo con fecha inválida – verificar mensaje de error
78	Crear post  - programarlo con hora inválida – verificar mensaje de error
79	Crear post – asignarle url inválida – verificar que de nuevo tenga la url por defecto
80	Crear post – programarlo – dar clic en set it live now – verificar que la fecha vuelve al valor original
81	Crear post - programarlo con fecha en el pasado - verificar mensaje de error
82	Crear post – destacarlo – publicarlo - verificar que aparece en la lista de posts destacados
83	Crear post – agregarle inyección de código en el footer  - publicar – verificar que el post contenga el footer
84	Crear post – agregarle inyección de código en el footer  - publicar – verificar que el post contenga el footer – editar el footer – actualizar - verificar el cambio
85	Crear post – agregar meta data - publicar – verificar que el post contenga la meta data
86	Crear post – agregar meta data - publicar – verificar que el post contenga la meta data – editar metadata – actualizar - verificar el cambio
87	Crear post – agregar twitter data - publicar – verificar que el post contenga twitter data
88	Crear post – agregar twitter data - publicar – verificar que el post contenga twitter data – editar twitter data – actualizar - verificar el cambio
89	Crear post con titulo y con opción (+) Email, verificar que post quedó en estado published
90	Crear página con nombre, descripción y con opción (+) Youtube (pegar link), verificar que página quedó en estado published.

```
### Escenarios Nicolas:
```
91
92
93
94
95
96
97
98
99
100
101
102
103
104
105
106
107
108
109
110
111
112
113
114
115
116
117
118
119
120
```