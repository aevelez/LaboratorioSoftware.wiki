# Flujo de la información

* Se abre la aplicación de escritorio.
* Se realiza la captura de la imagen de la cedula de ciudadanía a través de un dispositivo, ya sea un scanner (recomendado) o una cámara.
* Se carga la imagen en la aplicación
* Se inicia la captura del video a través de la cámara 
* La aplicación captura el video y extrae un fotograma de este, el cual será enviado al API de reconocimiento facial de Azure.
* La aplicación obtiene la respuesta del API indicándole si fue posible detectar un rostro.
* Si fue posible detectar el rostro se procede a enviar la imagen de la cedula de ciudadanía previamente cargada al API de reconocimiento facial de Azure.
* La aplicación obtiene la respuesta del API indicándole si fue posible encontrar un rostro.
* Si se tiene la respuesta exitosa de los dos reconocimientos faciales anteriores la aplicación usa el API de reconocimiento facial de Azure enviándole los identificadores únicos de los rostros previamente detectados y este le retorna una respuesta de similitud entre ambos, incluyendo un porcentaje de confianza del resultado
* Si el resultado es que los rostros son idénticos, la aplicación muestra un mensaje indicando el porcentaje de confianza del resultado y detiene la captura de video de la cámara.

## Diagrama de Flujo


![Diagrama de contexto](https://github.com/aevelez/LaboratorioSoftware/blob/master/LiveCameraSample/assets/DiagramadeFlujo.png)