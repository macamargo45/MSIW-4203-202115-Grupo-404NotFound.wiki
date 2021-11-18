Perfilamiento fue ejecutado en el emulador Pixel 3a API 30.

# Resultados perfilamiento inicial

* [Video con resumen del perfilamiento](https://uniandes-my.sharepoint.com/:v:/g/personal/j_monterov_uniandes_edu_co/ETEZ8XRzB3RFoadGgGi-MZgBAu5AYWMyFAJpcJCWsmz6ww?e=tEuKXY)
* [Video con detalle de memoria y CPU del perfilamiento](https://uniandes-my.sharepoint.com/:v:/g/personal/j_monterov_uniandes_edu_co/EYfQQ-ecPyJApfVZZkQZ9OQB4i0vCu9XVuBaGAEpS7CPKQ?e=IxF4Ce)

## Conclusiones

* Pico de uso de red al inicio de la aplicación: carga de las imágenes de la lista de albumes, no vuelve a ocurrir dado que por defecto Picasso hace caching de las imágenes, por lo que en los siguientes ingresos a la pantalla de albumes solo se cargan los demás datos del API
* Cada vez que se ingresa a una de las listas se hace peticiones de red y se recibe información por la red al no estar la información en cache.
* El thread de Picasso cuando está idle toma una porción fija del procesamiento de CPU
* La mayoría del gasto de CPU es renderizando las diferentes vistas y layouts. Estos componentes también tienen bastante consumo de memoria
* Las imágenes que se descargan de internet consumen mucha memoria por tener un tamaño grande por ejemplo 1024*1024, 820*820, 553*564, lo cual hace que consuman mucha memoria
* El icono del menú de coleccionistas está tomando bastante memoria, pareciera tener un tamaño más elevado de lo necesario
* Voltear el dispositivo genera picos de consumo de memoria
* Cada vez que se ingresa a una pantalla se están generando picos de consumo de capacidad del CPU, pero inmediatamente vuelven abajo.

# Resultados perfilamiento tras cambios

# Gráficas comparativas de ambos perfilamientos

## Lista de albumes y detalle de album

**Pasos seguidos:** carga aplicación en lista de albumes, ir al detalle del primer álbum, volcar el teléfono, enderezar el teléfono, volver a la lista de álbumes

|Criterio| Versión sin mejoras |Versión con mejoras|
|--------|-------------------|------------------|
|General|![image](https://user-images.githubusercontent.com/78028512/141920342-379eb4a3-8795-4072-89ce-2888a7374d19.png)||
|CPU|![image](https://user-images.githubusercontent.com/78028512/141921490-2102f189-183f-4e0b-88b9-7fee13510a6e.png)||
|Memoria|![image](https://user-images.githubusercontent.com/78028512/141921625-93f78a81-c8aa-42e8-886a-adb30c7a949c.png)||
|Red|![image](https://user-images.githubusercontent.com/78028512/141921724-7fd182a5-81ed-4c45-99eb-bef9314a5c1c.png)||
|Energia|![image](https://user-images.githubusercontent.com/78028512/141921795-5886b362-9290-4ca4-aff6-15bf42f5bb79.png)||

## Lista de músicos y detalle de músicos

**Pasos seguidos:** carga aplicación en lista de albumes, ir a lista de músicos, ver detalle del músico, volcar teléfono, enderezar teléfono, ir al detalle del primer álbum, volver, ir al detalle del segundo álbum, volver, volver.

|Criterio| Versión sin mejoras |Versión con mejoras|
|--------|-------------------|------------------|
|General|![image](https://user-images.githubusercontent.com/78028512/141922144-9e0e7796-c890-41a6-8f31-aea7cef5802a.png)||
|CPU|![image](https://user-images.githubusercontent.com/78028512/141922294-b7be1c59-162a-4b35-9df2-6bf324835d76.png)||
|Memoria|![image](https://user-images.githubusercontent.com/78028512/141922375-0756bc74-48af-4fff-9453-9d4c1a1fbf59.png)||
|Red|![image](https://user-images.githubusercontent.com/78028512/141922431-7f12a300-508e-4dcb-834b-79f1bb226a84.png)||
|Energia|![image](https://user-images.githubusercontent.com/78028512/141922517-30d0df3c-5a16-4d63-b8b5-ea72b766d7e2.png)||

## Lista de coleccionistas

**Pasos seguidos:** carga aplicación en lista de albumes, ir a la lista de coleccionistas, voltear el teléfono, enderezar el teléfono, volver.

|Criterio| Versión sin mejoras |Versión con mejoras|
|--------|-------------------|------------------|
|General|![image](https://user-images.githubusercontent.com/78028512/141922834-0dc28219-fa15-4491-a6b6-7f603877b3a7.png)||
|CPU|![image](https://user-images.githubusercontent.com/78028512/141922894-8e09c286-e6a3-4ac4-a13a-6d6dd003dfb2.png)||
|Memoria|![image](https://user-images.githubusercontent.com/78028512/141922945-335c9ce3-a6c9-4a8d-ada9-46d91dea7359.png)||
|Red|![image](https://user-images.githubusercontent.com/78028512/141923012-3a47aa5e-bcaf-4b40-9d3a-bb7bb4f5e673.png)||
|Energia|![image](https://user-images.githubusercontent.com/78028512/141923042-f85f990e-2b03-4b84-a153-d812e84a9336.png)||