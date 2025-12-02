_**Manual de Usuario — Proyecto Árbol Genealógico**_


***

**Índice**


1. Introducción

1. Requisitos del Sistema

1. Instalación

1. Pantalla Principal

1. Gestión de Familiares

* >  Agregar familiar

* >  Editar o ver familiar

* >  Eliminar familiar

6. Visualización del Árbol Genealógico

7. Mapa de Residencias

9. Estadísticas del Árbol

10. Gestión del Archivo del Árbol

1. Preguntas Frecuentes


***


_**Introducción**_

El sistema de Árbol Genealógico permite registrar familiares, gestionar relaciones (hijos, parejas), visualizar el árbol completo, calcular distancias entre residencias y obtener estadísticas sobre la familia

**El programa usa:**

* > Una estructura tipo árbol con hijos enlazados

* > Un grafo de residencias

* > Cálculo de distancias geográficas

* > Persistencia automática en archivo JSON


***


_**Requisitos del Sistema**_

**Sistema operativo compatible:**

*  > Windows 10 o superior

**Software necesario:**

* > .NET 9 SDK

* > Permisos de escritura para guardar el archivo arbol_genealogico.json


***


_**Instalación**_

**1. Clonar el repositorio desde GitHub**

`git clone <URL_DEL_REPOSITORIO>`


**2. Abrir el proyecto en Visual Studio / VS Code**

**3. Ejecutar:**

`dotnet run`


***


_**Pantalla Principal**_

captura de la ventana principal


**La pantalla principal contiene:**

* > Menú lateral con las opciones del sistema

* > Área de trabajo donde se mostrará el árbol, mapa o estadísticas

* > Botón para salir del sistema

**Opciones disponibles:**

* > Ver Mapa

* > Estadísticas

* > Eliminar Árbol

* > Salir


***


_**Gestión de Familiares**_

**Agregar un Familiar**

captura del formulario para agregar familiar


**Para agregar un familiar:**

1. Ingresar nombre, cédula, edad, fecha de nacimiento

1. Agregar coordenadas reales (latitud / longitud)

1. Seleccionar foto (opcional)

1. Elegir si es:

* > Primer miembro del árbol

* > Hijo de alguien

* > Pareja de alguien

**El sistema valida:**

> * La edad del hijo debe ser menor que la del progenitor

> * No se pueden registrar dos parejas para una misma persona

**El árbol se actualiza y se guarda automáticamente.**


***


**Ver Información de un Familiar**

captura del popup con la información del familiar


**Incluye:**

> * Foto

> * Datos personales

> * Número de hijos

> * Pareja

> * Tiempo de relación (si aplica)

> * Distancias con otros familiares


***


**Eliminar Familiar o Todo el Árbol**

captura de confirmación de borrado


**Eliminar árbol:**

* > Borra la raíz

* > Desaparecen todas las relaciones

* > Se elimina el archivo JSON


***


**Visualización del Árbol Genealógico**

 captura del árbol dibujado


**La vista del árbol muestra:**

* > Familiares en cajas rectangulares

* > Hijos conectados con líneas

* > Parejas conectadas con barra horizontal

* > Colores diferentes:

* > > Familia de sangre → verde

* > > Familia política → azul

**Opciones:**

> * Navegación con el mouse

> * Seleccionar un familiar dando clic para ver detalles


***


**Mapa de Residencias**

captura del mapa


**El mapa muestra:**

* > Marcadores con la ubicación real de cada familiar

* > Tooltip al pasar el mouse con:

* > > Nombre

* > > Latitud / Longitud

* > Uniones opcionales entre familiares

* > Zoom y arrastre

**Internamente usa GMap.NET**


***


**Estadísticas del Árbol**

captura del módulo de estadísticas


**Se muestran:**

* > Par más cercano (menor distancia geográfica)

* > Par más lejano

* > Distancia promedio

* > Total de familiares registrados

* > Total de conexiones familiares

**El cálculo utiliza el grafo interno generado automáticamente**


***


**Gestión del Archivo del Árbol**

**El sistema usa el archivo:**

`arbol_genealogico.json`


**Este archivo:**

* > Se guarda automáticamente al agregar familiar, hijo o pareja

* > Se elimina con la opción "Eliminar árbol"

* > Se carga automáticamente al iniciar la aplicación

**Estructura del archivo:**

* > Lista de familiares

* > Índice de la raíz

* > Relación entre nodos por índices


***


**Preguntas Frecuentes**

**¿Qué pasa si cierro el programa?**

> El árbol se guarda automáticamente, no se pierde información

**¿Qué pasa si elimino el archivo JSON?**

> El sistema inicia con un árbol vacío

**¿Puedo agregar hermanos directamente?**

> No

**¿Se puede tener más de una pareja?**

> No. El sistema evita añadir más de una pareja a un familiar