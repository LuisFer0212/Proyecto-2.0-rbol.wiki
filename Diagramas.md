# Diagramas del sistema

En esta sección se presentan los diagramas principales del proyecto **Proyecto 2.0 Árbol**:  
un diagrama de arquitectura a alto nivel y un diagrama de clases simplificado con las clases
más importantes de la lógica del sistema.

---

## 1. Diagrama de arquitectura

![Diagrama de arquitectura del sistema](Arquitectura-Arbol.png)
<img width="889" height="426" alt="Arquitectura Árbol" src="https://github.com/user-attachments/assets/3d8a26ff-4f41-4d8a-87c2-431421e04da7" />


El diagrama de arquitectura muestra el sistema dividido en bloques lógicos que permiten
entender cómo se relacionan los componentes principales:

- **Usuario**  
  Representa a la persona que utiliza la aplicación desde una PC con Windows.  
  Su único punto de interacción es la interfaz gráfica de la aplicación.

- **UI Frontend (WinForms)**  
  Agrupa las pantallas de la aplicación:
  - **UI Árbol**: ventana principal, control de dibujo del árbol y formularios para
    agregar o ver familiares.
  - **UI Mapa**: vista que muestra a los familiares sobre un mapa usando sus
    coordenadas.
  - **UI Estadísticas**: ventana que presenta el par más cercano, el par más lejano
    y la distancia promedio entre familiares.  
  Todas estas pantallas delegan la lógica en las clases de dominio; no acceden
  directamente a archivos ni servicios externos.

- **Lógica y estructuras de datos**  
  Contiene el núcleo del sistema:
  - **Árbol genealógico** (`ArbolGenealogico` + `Familiar`), donde se construye y
    valida la estructura del árbol.
  - **Estructuras propias** (`ListaEnlazada`, `Cola`), que sustituyen a las colecciones
    genéricas de .NET en la lógica.
  - **Grafo de residencias** (`GrafoResidencias` + `GeoHelper`), encargado de modelar
    distancias entre familiares y calcular las métricas usadas por el mapa y las
    estadísticas.

- **Almacenamiento (archivo JSON)**  
  El archivo `arbol_genealogico.json` guarda el estado completo del árbol.  
  La clase `ArbolGenealogico` es responsable de leer y escribir este archivo, de
  forma que la UI nunca trabaja directamente con la persistencia.

- **Servicio de mapas (GMap.NET / Internet)**  
  Es el servicio externo utilizado para mostrar el mapa de fondo.  
  La **UI Mapa** se apoya en este servicio para renderizar el mapa, mientras que
  la capa de lógica aporta los datos de ubicación de cada familiar.

En conjunto, el diagrama deja claro que el usuario interactúa con la UI, la UI
se comunica con la lógica y estructuras de datos, la lógica persiste la
información en el archivo JSON y la UI de mapa se apoya en el servicio externo
de mapas para la visualización geográfica.

---

## 2. Diagrama de clases

![Diagrama de clases principal](Clases-Arbol.png)
<img width="1733" height="400" alt="Clases Árbol" src="https://github.com/user-attachments/assets/8691412d-6206-46c2-a2b8-4d7aee05b3b8" />


El diagrama de clases muestra solo las clases más importantes del proyecto,
agrupadas en dos bloques: **Lógica / Dominio** e **Interfaz (WinForms)**.

### 2.1. Lógica / Dominio

- **`Familiar`**  
  Modela a cada persona del árbol. Contiene los datos personales básicos y,
  a nivel conceptual, mantiene los enlaces con su progenitor, hijos, hermanos
  y pareja. Es la unidad básica sobre la que trabaja todo el sistema.

- **`ArbolGenealogico`**  
  Administra el árbol completo. Mantiene la referencia a la raíz (`Raiz`) y
  ofrece operaciones para agregar el primer miembro, insertar hijos y parejas,
  obtener todos los familiares y guardar/cargar el árbol desde el archivo JSON.
  Además, se comunica con el grafo de residencias para obtener estadísticas.

- **`ListaEnlazada<T>`**  
  Implementa una lista enlazada genérica propia, con operaciones básicas como
  agregar elementos, eliminar por posición y convertir la lista a un arreglo.
  Se utiliza en la lógica para almacenar colecciones sin depender de `List<T>`.

- **`Cola<T>`**  
  Implementa una cola genérica propia, con operaciones de encolar, desencolar y
  consultar el primer elemento. Se usa en algoritmos de recorrido y en el manejo
  del grafo.

- **`GrafoResidencias`**  
  Representa un grafo donde los nodos son familiares y las aristas reflejan las
  distancias entre sus ubicaciones. Usa `ListaEnlazada<Familiar>` y una matriz
  de `double` para almacenar distancias, y ofrece métodos para obtener el par
  más lejano, el par más cercano y la distancia promedio.

- **`GeoHelper`**  
  Clase estática de apoyo que calcula la distancia geográfica entre dos puntos
  a partir de sus coordenadas. Es utilizada por `GrafoResidencias` para llenar
  la matriz de distancias.

### 2.2. Interfaz (WinForms)

- **`MainForm`**  
  Ventana principal de la aplicación. Mantiene una instancia de
  `ArbolGenealogico` y compone un `TreeCanvas` para dibujar el árbol. Desde
  aquí se abren el mapa, las estadísticas y la ventana de gestión de
  familiares.

- **`TreeCanvas`**  
  Control encargado de representar visualmente el árbol genealógico. Consulta a
  `ArbolGenealogico` para conocer la estructura del árbol y abre
  `GestionarFamilia` cuando el usuario desea agregar un familiar.

- **`GestionarFamilia`**  
  Ventana utilizada para crear o modificar familiares. Trabaja con
  `ArbolGenealogico` y con instancias de `Familiar` para registrar en el árbol
  la información capturada en la interfaz.

- **`MapaForm`**  
  Interfaz que muestra el mapa con los familiares. Se apoya en
  `ArbolGenealogico` y `GrafoResidencias` para obtener la lista de personas y
  sus distancias.

- **`StatisticsForm`**  
  Ventana que consume los datos de `ArbolGenealogico` (y del grafo asociado)
  para presentar al usuario las estadísticas de distancia.

- **`Theme`**  
  Clase estática que centraliza colores y estilos visuales, y que es utilizada
  por las distintas ventanas para mantener una apariencia consistente.

Este diagrama permite ver de forma resumida cómo la capa de interfaz depende de
la capa de lógica, mientras que el dominio organiza las estructuras de datos
propias y los algoritmos que sostienen el funcionamiento del proyecto.
