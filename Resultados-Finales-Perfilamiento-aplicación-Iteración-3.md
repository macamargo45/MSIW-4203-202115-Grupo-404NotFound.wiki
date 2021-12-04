1. El consumo de datos de red sigue siendo bajo al continuar el uso de cache para todas las listas. Solo que ahora se hace llamada nuevamente después de agregar un album para refrescar el cache.
<br/>Ingreso inicial y cambio muchas veces sobre la lista de items
![](https://user-images.githubusercontent.com/78028512/144726363-28c5b657-5979-4896-b116-5a33cd277268.png)

<br/>Actividad posterior a agregar album y asignar album a musico
![](https://user-images.githubusercontent.com/78028512/144726389-7d937572-9a53-472b-98de-59b38f9c195e.png)
2. Al usar el cache ya solo el primer ingreso a la lista hace uso de la red, el resto usa el cache. En la imagen el main activity y los primeros dos puntos rosados son el ingreso a las pantallas de listas. Los últimos 3 puntos rosados son el retorno a esas mismas pantallas y el ingreso a las pantallas de crear                 album y asignar album a músico

3. El consumo de memoria en un emulador sigue estabilizándose entre 90MBy 100MB
<br/>![](https://user-images.githubusercontent.com/78028512/144726114-2d591c40-cc80-40e7-8c78-e3a3f46a8737.png)

4. Voltear el dispositivo sigue generando picos de procesamiento
![](https://user-images.githubusercontent.com/78028512/144726147-df37a1ee-423f-4099-88ea-dafbaba38d21.png)

5. La primera vez que se ingresa a una pantalla se están generando picos de consumo de capacidad del CPU, sin embargo, un en las siguientes ocasiones en que se ingresa a la pantalla el pico de procesamiento es menor, este comportamiento se mantiene de la versión anterior<br/>
Primer ingreso:<br/>
![](https://user-images.githubusercontent.com/78028512/144726210-926ef58a-4bf9-41ee-9698-211570db4c9a.png)

Segundo ingreso:<br/>
![](https://user-images.githubusercontent.com/78028512/144726182-57832b0b-d25e-4910-84a9-e02b87257786.png)

6. El uso de memoria en el dispositivo físico se estabiliza entre 200MB y 230MB
![](https://user-images.githubusercontent.com/78028512/144726334-9cade30f-ec3d-4ded-a293-7bcb59ac7a56.png)
