Perfilamiento fue ejecutado en el emulador Pixel 3a API 30.

# Resultados perfilamiento inicial

* [Video con resumen del perfilamiento](https://uniandes-my.sharepoint.com/:v:/g/personal/j_monterov_uniandes_edu_co/ETEZ8XRzB3RFoadGgGi-MZgBAu5AYWMyFAJpcJCWsmz6ww?e=tEuKXY)
* [Video con detalle de memoria y CPU del perfilamiento](https://uniandes-my.sharepoint.com/:v:/g/personal/j_monterov_uniandes_edu_co/EYfQQ-ecPyJApfVZZkQZ9OQB4i0vCu9XVuBaGAEpS7CPKQ?e=IxF4Ce)

## Conclusiones

1. Pico de uso de red al inicio de la aplicación: carga de las imágenes de la lista de albumes, no vuelve a ocurrir dado que por defecto Picasso hace caching de las imágenes, por lo que en los siguientes ingresos a la pantalla de albumes solo se cargan los demás datos del API<br/>

| Primera visualización de la pantalla de lista de albumes| Segunda visualización de pantalla lista de albumes|
|---|---|
| ![](https://user-images.githubusercontent.com/78028512/142518654-9878cbfb-bdb4-4636-acf7-6c70f2b25679.png) | ![](https://user-images.githubusercontent.com/78028512/142518798-fdb94c53-0a6a-409b-860f-e611b29d868e.png)|

2. Cada vez que se ingresa a una de las listas se hace peticiones de red y se recibe información por la red al no estar la información en cache.
![](https://user-images.githubusercontent.com/78028512/142519291-598abc73-809d-45d2-b9a8-19f635785cf7.png)
3. El thread de Picasso cuando está idle toma una porción fija del procesamiento de CPU
4. La mayoría del gasto de CPU es renderizando las diferentes vistas y layouts. Estos componentes también tienen bastante consumo de memoria
<br/>Consumo de CPU: <br/>
![](https://user-images.githubusercontent.com/78028512/142519967-bf95d795-6b74-404f-b644-35b08c851a0c.png)
<br/>Consumo de Memoria: <br/>
![](https://user-images.githubusercontent.com/78028512/142553400-b332e79e-6b47-4174-9214-8dfb4dabb679.png)
<br/>![](https://user-images.githubusercontent.com/78028512/142553772-2676c430-96cd-40d1-be21-a27d5703e67e.png)
5. Las imágenes que se descargan de internet consumen mucha memoria por tener un tamaño grande por ejemplo 1024x1024, 820x820, 553x564
<br/>![](https://user-images.githubusercontent.com/78028512/142552918-af4521cf-bc7d-49d4-9c0b-3d5a6318c048.png)
6. El icono del menú de coleccionistas está tomando bastante memoria, pareciera tener un tamaño más elevado de lo necesario
7. Voltear el dispositivo genera picos de consumo de memoria
8. Cada vez que se ingresa a una pantalla se están generando picos de consumo de capacidad del CPU, pero inmediatamente vuelven abajo.<br/>
![](https://user-images.githubusercontent.com/78028512/142520276-e1072742-b20a-40a7-952d-064c2db78f3b.png)
<br/>![](https://user-images.githubusercontent.com/78028512/142520438-7fa9fe84-4e4d-4741-a799-693a66a21a0b.png)

# Resultados perfilamiento tras cambios
