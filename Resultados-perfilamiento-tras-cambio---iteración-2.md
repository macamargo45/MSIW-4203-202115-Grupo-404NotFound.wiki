# Resultados perfilamiento tras cambios

1. Las imágenes se siguen guardando en cache de Picasso, solo que ahora tampoco se hacen llamados para los otros ingresos a las pantallas.<br/>}

| Primera visualización de la pantalla de lista de albumes| Segunda visualización de pantalla lista de albumes|
|---|---|
| ![](https://user-images.githubusercontent.com/78028512/142780702-acc7f12d-ad5d-491a-9064-cc20633ed7dd.png) | ![](https://user-images.githubusercontent.com/78028512/142780742-80e5d8d3-3ebc-44f3-ac6a-061afe67ac2c.png) |
2. Al usar el cache ya solo el primer ingreso a la lista hace uso de la red, el resto usa el cache

8. El uso de la memoria se estabiliza en alrededor de 100MB y 90MB, pese a que ahora se tiene el cache el memoria
![](https://user-images.githubusercontent.com/78028512/142779537-fc34f7b8-e7c4-4a24-abae-277435174e50.png)
