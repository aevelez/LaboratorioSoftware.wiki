## Microsoft Azure Cognitive Services

¿Qué es Azure Cognitive Services?
Cognitive Services pone la inteligencia artificial al alcance de todos los desarrolladores, sin necesidad de que tengan conocimientos de aprendizaje automático. Basta con una llamada API para incorporar la capacidad de ver, escuchar, hablar, buscar, comprender y acelerar la toma de decisiones en las aplicaciones.

https://azure.microsoft.com/es-es/services/cognitive-services/

## Face
Servicio de inteligencia artificial que analiza caras en imágenes
 
![](https://github.com/aevelez/LaboratorioSoftware/blob/master/LiveCameraSample/assets/1.png)

Comprobación facial
Compruebe la probabilidad de que dos caras pertenezcan a la misma persona y obtenga una puntuación de confianza.

![](https://github.com/aevelez/LaboratorioSoftware/blob/master/LiveCameraSample/assets/2.png) 

## Precios:

![](https://github.com/aevelez/LaboratorioSoftware/blob/master/LiveCameraSample/assets/3.png)
 
https://azure.microsoft.com/es-es/pricing/details/cognitive-services/face-api/

## Atributos y detección de caras

La detección de caras es la acción de búsqueda de caras humanas en una imagen y, opcionalmente, la devolución de distintos tipos de datos relacionados con las caras.

https://docs.microsoft.com/es-es/azure/cognitive-services/face/concepts/face-detection

### Id. de cara
El identificador de cara es una cadena de identificador único para cada cara detectada en una imagen. Puede solicitar un identificador de cara en su llamada API Face - Detect.
Puntos de referencia de cara
Los puntos de referencia de cara son un conjunto de puntos fáciles de encontrar en una cara como, por ejemplo, las pupilas o la punta de la nariz. De forma predeterminada, existen 27 puntos de referencia predefinidos. La ilustración siguiente muestra los 27 puntos:

![](https://github.com/aevelez/LaboratorioSoftware/blob/master/LiveCameraSample/assets/5.png)
 
Las coordenadas de los puntos se devuelven en unidades de píxeles.

## Atributos

Los atributos son un conjunto de características que la API Face - Detect puede, opcionalmente, detectar. Se pueden detectar los siguientes atributos:
Edad. Edad estimada en años de una cara determinada.
Desenfoque. Desenfoque de la cara de la imagen. Este atributo devuelve un valor entre cero y uno, así como una clasificación informal de bajo, medio o alto.

### Emoción. 
Lista de emociones con una confianza de detección para la cara determinada. Las puntuaciones de confianza están normalizadas y las puntuaciones de todas las emociones suman uno. Las emociones detectadas son felicidad, tristeza, neutralidad, ira, desprecio, asco, sorpresa y temor.

### Exposición.
Exposición de la cara de la imagen. Este atributo devuelve un valor entre cero y uno, así como una clasificación informal de underExposure, goodExposure o overExposure.

### Vello facial. 
Presencia estimada de vello facial y longitud de la cara determinada.

### Sexo. 
Sexo estimado de la cara determinada. Los valores posibles son hombre, mujer y sin sexo definido.

### Gafas. 
Si la cara determinada tiene gafas. Los valores posibles son NoGlasses, ReadingGlasses, Sunglasses y Swimming Goggles.

### Pelo. 
Tipo de pelo de la cara. Este atributo muestra si el pelo está visible, así como la calvicie y el color de pelo que se detecten.

### Posición de la cabeza. 
Orientación de la cara en un espacio 3D. Este atributo se describe mediante los ángulos de rotación alrededor del eje x (pitch), 
de rotación y de rotación alrededor del eje y (yaw) en grados. Los intervalos de valores son de -90 a 90 grados, de -90 a 90 grados y de-90 a 90 grados, respectivamente. Consulte el siguiente diagrama de asignaciones de ángulos:

![](https://github.com/aevelez/LaboratorioSoftware/blob/master/LiveCameraSample/assets/6.jpg)
 
### Maquillaje. 
Si la cara está maquillada. Este atributo devuelve un valor booleano para eyeMakeup y lipMakeup.

### Ruido. 
Ruido visual detectado en la cara de la imagen. Este atributo devuelve un valor entre cero y uno, así como una clasificación informal de bajo, medio o alto.

### Oclusión. 
Si hay objetos que bloquean partes de la cara. Este atributo devuelve un valor booleano para eyeOccluded, foreheadOccluded y mouthOccluded.
Sonrisa. Expresión sonriente de la cara determinada. Este valor se encuentra entre cero para no sonriente y uno para muy sonriente.


## Métodos utilizados del API:

Se utilizan dos métodos por Http post

### Metodo Detect

Detecta rostros humanos en una imagen, devuelve rectángulos de rostros y, opcionalmente, con faceIds, puntos de referencia y atributos.
•	No se almacenará ninguna imagen. Solo las características de la cara extraídas se almacenarán en el servidor. El faceId es un identificador de la función de rostro y se utilizará en Face - Identify, Face - Verify y Face - Find Similar. Las funciones faciales almacenadas caducarán y se eliminarán 24 horas después de la llamada de detección original.
•	Se admiten los formatos JPEG, PNG, GIF (el primer fotograma) y BMP. El tamaño de archivo de imagen permitido es de 1 KB a 6 MB.
•	El tamaño de rostro mínimo detectable es de 36x36 píxeles en una imagen que no supere los 1920x1080 píxeles. Las imágenes con dimensiones superiores a 1920 x 1080 píxeles necesitarán un tamaño de cara mínimo proporcionalmente mayor.
•	Para obtener resultados óptimos al consultar Face - Identify, Face - Verify y Face - Find Similar ('returnFaceId' es verdadero), use caras que sean: frontales, transparentes y con un tamaño mínimo de 200x200 píxeles (100 píxeles entre los ojos) .
   https://westus.dev.cognitive.microsoft.com/docs/services/563879b61984550e40cbbe8d/operations/563879b61984550f30395236
   
## Método Verify

Verifique si dos caras pertenecen a la misma persona o si una cara pertenece a una persona.
Observaciones:
Una mayor calidad de imagen de la cara significa una mejor precisión de identificación. Considere caras de alta calidad: frontal, clara y el tamaño de la cara es de 200x200 píxeles (100 píxeles entre los ojos) o más.
 https://westus.dev.cognitive.microsoft.com/docs/services/563879b61984550e40cbbe8d/operations/563879b61984550f3039523a

## Modelo de detección utilizado

El servicio Face emplea modelos de aprendizaje automático para realizar operaciones en caras humanas de imágenes. Actualmente se soportan dos modelos de detección:
 
![](https://github.com/aevelez/LaboratorioSoftware/blob/master/LiveCameraSample/assets/7.png)

Para el proyecto se utiliza el modelo de detección detection_02
https://docs.microsoft.com/en-us/azure/cognitive-services/face/

## Microsoft.Azure.CognitiveServices.Vision.Face

Es el SDK official de Microsoft para la conexión y consumo de los servicios de reconocimiento facial, se está usando la versión 2.6.0

https://github.com/Azure/azure-sdk-for-net


## OpenCvSharp4

Wrapper de OpenCV para .NET
OpenCV (Open Source Computer Vision Library) es una biblioteca de software de visión artificial y aprendizaje automático de código abierto. OpenCV se creó para proporcionar una infraestructura común para aplicaciones de visión por computadora y para acelerar el uso de la percepción de la máquina en los productos comerciales. Al ser un producto con licencia BSD, OpenCV facilita que las empresas utilicen y modifiquen el código.

https://github.com/shimat/opencvsharp
