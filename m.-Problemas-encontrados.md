## JSON:

Al principo se usa la biblioteca de "rapidjson" pero al momento de implementarla se presentaron errores los cuales eran difíciles de resolver o de cierta manera no se podían resolver ya que la biblioteca no estaba bien optimizada, por lo que hacía su trabajo pero si se veía forzada presentaba errores en serialización y deserialización de clases y objetos en sí.

La solución que se le encontró a este problema fue usar el serializador y deserializador de la biblioteca "Qt", la cual maneja la interfaz, ya que posee diversas funciones.

## SMS:
Se intento implementar por medio de un Api que funcionara como intermediario a la hora de enviar los sms, el problema fue que la Api usada no recibia ni entregaba mensajes a nuestro pais, por lo cual se tuvo que usar numeros de E.E.U.U de forma temporal
## Servidor:

Cuando se empezó a montar el servidor se obtuvieron problemas, ya que la mayoría de ejemplos estaban implementados para ser utilizados por librerías que solamente están en Windows, y nosotros al usar Linux no podíamos usarlos, por lo que la búsqueda fue un poco complicada, pero cuando se encontró el ejemplo adecuado, funcionó sin problemas.