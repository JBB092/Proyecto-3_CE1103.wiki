### Descripción del Problema
El proyecto consiste en desarrollar una aplicación móvil que promueva el Carpooling entre sus empleados, con el objetivo de reducir la cantidad de vehículos en sus instalaciones. La aplicación permitirá a los empleados con vehículos registrarse, indicar si tienen espacios disponibles y seleccionar a quiénes recoger en su ruta hacia la empresa. Por otro lado, los empleados que necesiten transporte podrán registrar sus requerimientos. La aplicación calculará rutas eficientes para el conductor y mostrará información en tiempo real, incluyendo la ubicación del conductor y el tiempo estimado de llegada. Los usuarios podrán calificar a los conductores, y la aplicación mostrará calificaciones promedio y relaciones de amistad con otros empleados. Para llevar a cabo este proyecto, se implementará un prototipo compuesto por tres elementos: EmployeeApp, DriverApp y CarpoolingServer, que interactuarán a través de archivos JSON y XML para gestionar toda la lógica del sistema, incluyendo el registro de usuarios, cálculo de rutas y estadísticas de los conductores. Este prototipo servirá para validar aspectos de usabilidad antes de la versión final del producto.

### Estructuras de Datos Desarrolladas

#### Grafo (Graph)

### Algoritmos Desarrollados 

#### Método algoritmoFloyd:
* Parámetro: Una matriz de adyacencia "matrizAdj" que representa el grafo ponderado.
* Retorna: Una cadena que contiene la matriz de caminos más cortos y una lista de los diferentes caminos más cortos entre los vértices.
* Descripción:Se inicializa una matriz matrizpesos con la misma información que la matriz de adyacencia.Se inicializan las matrices "caminos" y "caminosAux" para almacenar la información de los caminos más cortos.Se realiza un bucle triple para iterar sobre los vértices y actualizar los caminos más cortos utilizando el algoritmo de Floyd-Warshall.Se construye una cadena que representa la matriz de caminos más cortos.Se construye otra cadena que representa los diferentes caminos más cortos entre los vértices.