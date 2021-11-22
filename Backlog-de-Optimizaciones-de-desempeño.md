El backlog de optimizaciones de desempeño para este sprint incluye:

* Corrección de los items encontrados por el code inspector de Android studio, excepto en la categoría de Proofreading. El reporte de encuentra [aquí](https://uniandes-my.sharepoint.com/:u:/g/personal/j_monterov_uniandes_edu_co/Ea4yNpPymklJp63-OkHf5q0B10RN_x4LIIZPa5PjZz__kQ?e=mXSurJ)
* Separa la ejecución de las llamadas del API en un thread diferente (corrutinas)
* Implementar cache en memoria para las listas de objetos de albumes, músicos y coleccionistas
* Agregar android:background="@null" a todos los layouts nested que no sean el de la actividad principal.
* Almacenamiento en cache de las imágenes de los albumes y los artistas y reducir el tamaño de las imágenes para que el cache no tome tanta memoria
* Disminuir los objetos innecesarios en los fragmentos
* Remover los LinearLayouts y ConstraintLayouts innecesarios de las pantallas