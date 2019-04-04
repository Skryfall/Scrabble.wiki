JSON:

Al principo se usa la biblioteca de "rapidjson" pero al momento de implementarla se presentaron errores los cuales eran difíciles de resolver o de cierta manera no se podían resolver ya que la biblioteca no estaba bien optimizada, por lo que hacía su trabajo pero si se veía forzada presentaba errores en serialización y deserialización de clases y objetos en sí.

La solución que se le encontró a este problema fue usar el serializador y deserializador de la biblioteca "Qt", la cual maneja la interfaz, ya que posee diversas funciones.

SMS: