INCIDENCIA 01: Creación de TAG con nombre existente.

**Comportamiento esperado:**

La interfaz de usuario no debe permitir la creación de tags repetidos.  En caso de que el usuario intente crear un tag con un nombre ya existente, se le debe pedir que ingrese un nombre diferente y no se debe guardar el tag hasta que se satisfaga este requisito. Esto con el fin de verificar y diferenciar mediante pruebas e2e que dos tags son diferentes.

**Comportamiento actual:**

La interfaz permite crear un número indefinido de tags con el mismo nombre, lo que puede causar error al momento de verificar y diferenciar tags creados.

**Pasos para reproducir la falla:**

- Ingresar a la url http://localhost:2368/ghost para ir al panel de administración
- En el menú principal dar clic la opción "Tags"
- Ir a "New Tag"
- Ingresar en el campo "Name" un nombre de un tag ya existente
- Dar clic en "Save"

**Evidencias**

Video:  [Video explicativo](https://drive.google.com/file/d/1lAMKBNTlQgUSEObR2t0HDtsetKepfgu2/view?usp=sharing)

**Contexto**

Versión de la ABP: 3.41.1
Sistema operativo: Windows 11
Navegador:  Mozilla Firefox