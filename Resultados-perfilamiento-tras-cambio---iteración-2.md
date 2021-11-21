# Resultados perfilamiento tras cambios

1. Las imágenes se siguen guardando en cache de Picasso, solo que ahora tampoco se hacen llamados para los otros ingresos a las pantallas.<br/>

| Primera visualización de la pantalla de lista de albumes| Segunda visualización de pantalla lista de albumes|
|---|---|
| ![](https://user-images.githubusercontent.com/78028512/142780702-acc7f12d-ad5d-491a-9064-cc20633ed7dd.png) | ![](https://user-images.githubusercontent.com/78028512/142780742-80e5d8d3-3ebc-44f3-ac6a-061afe67ac2c.png) |

2. Al usar el cache ya solo el primer ingreso a la lista hace uso de la red, el resto usa el cache. En la imagen el main activity y los primeros dos puntos rosados son el ingreso a las pantallas de listas. Los ultimos 3 puntos rosados son el retorno a esas mismas pantallas<br/>
![](https://user-images.githubusercontent.com/78028512/142780893-e952c377-e44e-47bf-803a-b3d84a2928f6.png)

3. El thread de Picasso cuando está idle y en general picasso disminuyó el consumo de memoria
<br/>![](https://user-images.githubusercontent.com/78028512/142781920-a6dd0e71-5600-4518-960b-2606d7028d6c.png)

4. La mayoría del gasto de memoria renderizando las diferentes vistas y layouts se redujo.
<br/>![](https://user-images.githubusercontent.com/78028512/142781659-9bc74b77-eea2-41af-8b6f-14c4700aadc1.png)

5. El tamaño que toman las imágenes en memoria se redujo
<br/>![](https://user-images.githubusercontent.com/78028512/142781453-25b1c961-ebac-4c92-b24f-9b152e618db0.png)

6. Voltear el dispositivo sigue generando picos de procesamiento
<br/>![](https://user-images.githubusercontent.com/78028512/142782042-8d87e498-940a-4e44-b839-057398995b81.png)

7. La primera vez que se ingresa a una pantalla se están generando picos de consumo de capacidad del CPU, sin embargo, un en las siguientes ocasiones en que se ingresa a la pantalla el pico de procesamiento es menor, anteriormente no existia ninguna diferencia entre ambos ingresos. En la imagen los puntos rosados 1 y 3 son la misma pantalla, al igual que los puntos rosados 2 y 4
<br/<![](https://user-images.githubusercontent.com/78028512/142782092-e4f85cf3-d629-430c-a998-e01a5efbcde8.png)

8. El uso de la memoria se estabiliza en alrededor de 100MB y 90MB, pese a que ahora se tiene el cache el memoria
![](https://user-images.githubusercontent.com/78028512/142779537-fc34f7b8-e7c4-4a24-abae-277435174e50.png)

9. El uso de memoria en el dispositivo físico se estabiliza entre 200MB y 230MB, ya no sube sin control al moverse entre las diferentes pantallas
![](https://user-images.githubusercontent.com/78028512/142781098-a361b3eb-c71c-4d17-868e-16fb0c4c1a1a.png)
