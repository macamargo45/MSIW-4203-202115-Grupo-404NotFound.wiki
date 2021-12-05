# Pruebas exploratorias
## Pruebas aleatorias
Se realizaron alrededor de 5 rondas de pruebas aleatorias con los siguientes parametros
| ID   | Comandos                                                                          | Defectos hallados |
|------|-----------------------------------------------------------------------------------|-------------------|
| PA01 | adb shell monkey -p com.example.vinilos -s 1639022730282 --throttle 100 -v 100000 | 1                 |
| PA02 | adb shell monkey -p com.example.vinilos -s 1638965241948 -v 10000                 | 1                 |
| PA03 | adb shell monkey -p com.example.vinilos -s 1639022730282 -v 100000                | 0                 |
| PA04 | adb shell monkey -p com.example.vinilos -s 1639567700758 -v 10000                 | 0                 |
| PA05 | adb shell monkey -p com.example.vinilos -s 1639175186835 -v 10000                 | 1                 |

Se hallaron un total de 3 defectos que causan el cierre inesperado de la aplicación de los cuales 2 fueron capaces de ser reproducidos.

### Defectos
https://github.com/macamargo45/MSIW-4203-202115-Grupo-404NotFound/issues/120
https://github.com/macamargo45/MSIW-4203-202115-Grupo-404NotFound/issues/121
https://github.com/macamargo45/MSIW-4203-202115-Grupo-404NotFound/issues/118

## Pruebas sistematicas
Se corrieron pruebas sistematicas usando test lab de los cuales podemos destacar los siguientes resultados:

### Advertencias
El uso en la aplicación de interfaces fuera del Android SDK, que pueden causar problemas de compatibilidad si estas son vetadas o deprecadas en versiones futuras de Android.
![](https://user-images.githubusercontent.com/78863809/144729959-28d11c20-fcc9-4e68-aeba-193f62e722f6.png)

### Mapa de la aplicación
La herramienta fue capaz de generar un mapa de la aplicación dónde no se observan defectos visuales.
[![](https://user-images.githubusercontent.com/78863809/144730002-d223012a-3f90-441d-a1ac-24e13c5ad99d.png)](https://user-images.githubusercontent.com/78863809/144730002-d223012a-3f90-441d-a1ac-24e13c5ad99d.png)
(Click en la imagen para agrandar)

### Recorrido de la aplicacion video
[https://user-images.githubusercontent.com/78863809/144730005-a55df45a-6847-49d9-85f7-be79119c59c2.mp4](https://user-images.githubusercontent.com/78863809/144730005-a55df45a-6847-49d9-85f7-be79119c59c2.mp4)


# Pruebas de Desempeño
* [Reporte del Code analizer](https://uniandes-my.sharepoint.com/:u:/g/personal/j_monterov_uniandes_edu_co/EfhvWjXHpn1LrjETgKiNVXMBvHNLIshQ7a-XR2ey06ugeQ?e=heOn4g)
* [Perfilamiento de la aplicación al final del sprint](https://github.com/macamargo45/MSIW-4203-202115-Grupo-404NotFound/wiki/Resultados-Finales-Perfilamiento-aplicaci%C3%B3n-Iteraci%C3%B3n-3)

# Pruebas de accesibilidad
* [Resultados pruebas de accesibilidad inicial](https://github.com/macamargo45/MSIW-4203-202115-Grupo-404NotFound/wiki/Resultados-pruebas-de-accesibilidad-inicial)
* [Resultados pruebas de accesibilidad - ajustes](https://github.com/macamargo45/MSIW-4203-202115-Grupo-404NotFound/wiki/Resultados-pruebas-de-accesibilidad-ajustes)


# Pruebas E2E
## Pruebas en emulador Pixel 3A API 30x86
![](https://user-images.githubusercontent.com/78028512/144723401-4ae26cd9-005e-4ff2-bfd2-b67eee41c564.png)

## Pruebas en emulador 10.1”WXGA (Tablet) con API 26 Imagen Intel x86_64
![](https://user-images.githubusercontent.com/78028512/144724132-cb8a802a-e039-4bed-a607-797f9188f697.png)

## Pruebas en emulador Nexus 6 con Api 21 (Lollipop)
![image](https://user-images.githubusercontent.com/78028512/144727950-c46d1416-6da7-448b-869a-43d34937a9a0.png)

## Pruebas en dispositivo físico Samsung S21
![](https://user-images.githubusercontent.com/78028512/144724434-a5664664-25c4-4ed1-87c5-eeb8eabac1c9.png)