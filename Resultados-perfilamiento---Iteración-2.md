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
![](https://user-images.githubusercontent.com/78028512/142555280-e9054b18-ee23-4bc0-ac12-77513575745b.png)
4. La mayoría del gasto de CPU es renderizando las diferentes vistas y layouts. Estos componentes también tienen bastante consumo de memoria
<br/>Consumo de CPU: <br/>
![](https://user-images.githubusercontent.com/78028512/142519967-bf95d795-6b74-404f-b644-35b08c851a0c.png)
<br/>Consumo de Memoria: <br/>
![](https://user-images.githubusercontent.com/78028512/142553400-b332e79e-6b47-4174-9214-8dfb4dabb679.png)
<br/>![](https://user-images.githubusercontent.com/78028512/142553772-2676c430-96cd-40d1-be21-a27d5703e67e.png)
5. Las imágenes que se descargan de internet consumen mucha memoria por tener un tamaño grande por ejemplo 1024x1024, 820x820, 553x564
<br/>![](https://user-images.githubusercontent.com/78028512/142552918-af4521cf-bc7d-49d4-9c0b-3d5a6318c048.png)
6. Voltear el dispositivo genera picos de procesamiento
<br/>![](https://user-images.githubusercontent.com/78028512/142555979-3300034a-1928-4aab-a715-7212bfb0bfc3.png)<br/>
7. Cada vez que se ingresa a una pantalla se están generando picos de consumo de capacidad del CPU, pero inmediatamente vuelven abajo. <br/>
![](https://user-images.githubusercontent.com/78028512/142520276-e1072742-b20a-40a7-952d-064c2db78f3b.png)
<br/>![](https://user-images.githubusercontent.com/78028512/142520438-7fa9fe84-4e4d-4741-a799-693a66a21a0b.png)
8. El uso de la memoria se estabiliza en alrededor de 110MB
<br/>![](https://user-images.githubusercontent.com/78028512/142556225-5bc8a4de-76ac-4592-837a-c3de2d540441.png)
9. En un dispositivo físico la memoria crece sin control cundo se corre la aplicación sin ningún otra aplicación corriendo
<br/>![image](https://user-images.githubusercontent.com/78028512/142739549-9977226c-d146-4483-a93a-3170115588c3.png)
<br/>![image](https://user-images.githubusercontent.com/78028512/142739559-2ccad177-8753-48ac-871b-0cb94131ee2d.png)
# Resultados perfilamiento tras cambios
