# Consola
La red cuenta con una consola de codigos en un ambiente web, los siguientes son los comandos compatibles con la consola js deMedallo.

## Atributos Consola
Algunos atributos compatibles con la consola Web.

| Comando | Descripcion | Atributo | Modo de uso |
|:---------:|-------------|----------|-------------|
| **ping** | Enviar ping a un nodo. | * **nodeId** Id del nodo de destino.|  ping ``{nodeId}`` |
| **sendMessage** | Enviar texto o mensaje a un nodo. | * **nodeId** Id del nodo de destino. * **text** Texto a enviar. |  sendMessage ``{nodeId}`` ``{text}`` |
| **listPeer** | Obtener listado de los nodos conectados (Se muestra en json si esta habilitado). | * **infoComplete** Informacion completa true/false.|  listPeer ``{infoComplete}`` |
| **addPeer** | Agregar un nodo nuevo. | * **nodeId** Id del nodo para agregar.|  addPeer ``{nodeId}`` |

Si estas utilizando el archivo API.js está funcion es compatible con cualquier desarrollo.
