# PrintService

Descargar compilado: [PrintService](https://drive.google.com/file/d/1QmKbj4RxcBxKo3h1yCuGzoJ3CILFqbgC/view?usp=sharing)

# Tabla de Contenidos

1. [Introducción a PrinterServices](#introducción-a-printerservices)
2. [Endpoints de PrinterServices](#endpoints-de-printerservices)
   - [1. POST /print](#1-post-print)
     - [¿Qué hace?](#qué-hace-1)
     - [¿Cómo usarlo?](#cómo-usarlo-1)
     - [Respuestas](#respuestas-1)
   - [2. POST /print-pdf](#2-post-print-pdf)
     - [¿Qué hace?](#qué-hace-2)
     - [¿Cómo usarlo?](#cómo-usarlo-2)
     - [Respuestas](#respuestas-2)
     - [Ejemplo de Solicitud](#ejemplo-de-solicitud)
   - [3. GET /list](#3-get-list)
     - [¿Qué hace?](#qué-hace-3)
     - [¿Cómo usarlo?](#cómo-usarlo-3)
     - [Respuestas](#respuestas-3)
3. [Documentación para el endpoint `print`](#documentación-para-el-endpoint-print)
   - [Documentación del Objeto `settings`](#documentación-del-objeto-settings)
     - [Propiedades](#propiedades)
       - [`margins`](#margins)
       - [`paperSize`](#papersize)
       - [`printerName`](#printername)
   - [Documentación del Objeto `data`](#documentación-del-objeto-data)
     - [Estructura de `data`](#estructura-de-data)
       - [`actionType`](#actiontype)
       - [`bodyActionType`](#bodyactiontype)
         - [Para `write-image`](#para-write-image)
         - [Para `write-text`](#para-write-text)
         - [Para `write-line`](#para-write-line)
         - [Para `write-text-column`](#para-write-text-column)
         - [Para `write-code`](#para-write-code)
4. [Ejemplo para el endpoint `print`](#ejemplo-para-el-endpoint-print)

<a id="introducción-a-printerservices"></a>
# PrinterServices

Se ha desarrollado una solución integral denominada **PrinterServices**, la cual consiste en un **Worker Service** diseñado para manejar tareas de impresión a través de una API expuesta. Este servicio recibe solicitudes en formato JSON que contienen configuraciones específicas para la impresión en impresoras de tickets o facturas, ofreciendo una gran flexibilidad en la personalización del contenido impreso.

Una característica destacada de esta solución es la capacidad de realizar validaciones exhaustivas para cada tipo de escritura especificado en el JSON. Estas validaciones aseguran que los datos y formatos proporcionados cumplan con los requisitos previos antes de proceder con la impresión, lo que previene errores y garantiza que los documentos se generen con precisión y coherencia.

Además, la API permite la inclusión de imágenes tanto desde rutas locales como desde URLs de internet, lo que posibilita una mayor personalización de los documentos. Esto es ideal para agregar logotipos, códigos QR, o cualquier otra imagen que complemente el contenido textual.

Una funcionalidad adicional que potencia aún más esta solución es la capacidad de generar códigos QR y códigos de barras en formato 128. Esta característica es esencial para aplicaciones que requieren la generación de identificadores únicos o la codificación de información en un formato fácilmente escaneable.

En conjunto, **PrinterServices** ofrece una solución completa para la impresión de tickets y facturas, combinando flexibilidad, precisión, personalización y funcionalidad avanzada, convirtiéndolo en una herramienta indispensable para sistemas que requieren operaciones de impresión sofisticadas y confiables.

<a id="endpoints-de-printerservices"></a>
# Endpoints de PrinterServices

**PrinterServices** ofrece dos puntos finales principales para manejar impresiones:

<a id="1-post-print"></a>
## 1. `POST /print`

<a id="qué-hace-1"></a>
### ¿Qué hace?
Este punto final permite enviar datos para imprimir tickets o facturas. Se debe enviar un objeto con los datos necesarios en el cuerpo de la solicitud.

<a id="cómo-usarlo-1"></a>
### ¿Cómo usarlo?
- **Ruta:** `http://localhost:5000/Printer/print`
- **Método:** `POST`
- **Datos que debes enviar:** Un objeto con la información para imprimir (en formato JSON).

<a id="respuestas-1"></a>
### Respuestas
- **Éxito (Código 200):** Si todo está bien, recibirás el mensaje: `"Modelo creado exitosamente."`
- **Error (Código 400):** Si los datos enviados tienen problemas, recibirás un mensaje con detalles sobre el error.


<a id="2-post-print-pdf"></a>
## 2. `POST /print-pdf`

<a id="qué-hace-2"></a>
### ¿Qué hace?
Este punto final permite enviar un documento en formato Base64 para imprimirlo como PDF. Debes enviar el documento codificado en el cuerpo de la solicitud.

<a id="cómo-usarlo-2"></a>
### ¿Cómo usarlo?
- **Ruta:** `http://localhost:5000/Printer/print-pdf`
- **Método:** `POST`
- **Datos que debes enviar:** Un objeto con el documento PDF en formato Base64 (en JSON).

<a id="respuestas-2"></a>
### Respuestas
- **Éxito (Código 200):** Si todo está bien, recibirás el mensaje: `"Modelo creado exitosamente."`
- **Error (Código 400):** Si los datos enviados tienen problemas, recibirás un mensaje con detalles sobre el error.

<a id="ejemplo-de-solicitud"></a>
### Ejemplo de Solicitud
```json
{
  "printerName":"Nombre de la impresora"
  "document": "cadena_base64_del_pdf"
}
```

<a id="3-get-list"></a>
## 3. `GET /list`

<a id="qué-hace-3"></a>
### ¿Qué hace?
Este punto final devuelve una lista de todas las impresoras conectadas al equipo. La respuesta es un array de nombres de impresoras en formato JSON.

<a id="cómo-usarlo-3"></a>
### ¿Cómo usarlo?
- **Ruta:** `http://localhost:5000/Printer/list`
- **Método:** `GET`

<a id="respuestas-3"></a>
### Respuestas
- **Éxito (Código 200):** Si todo está bien, recibirás una lista de nombres de impresoras conectadas en formato JSON.
- **Error (Código 500):** Si ocurre un problema al obtener la lista de impresoras, recibirás un mensaje con detalles sobre el error.


<a id="documentación-para-el-endpoint-print"></a>
# Documentación para el endpoint `print`

<a id="documentación-del-objeto-settings"></a>
## Documentación del Objeto `settings`

El objeto `settings` configura los parámetros de impresión, que incluyen los márgenes del documento, el tamaño del papel y el nombre de la impresora.

<a id="propiedades"></a>
### Propiedades

<a id="margins"></a>
#### `margins`
- **Descripción**: Especifica los márgenes del documento.
  - **Tipo**: Objeto con las propiedades:
    - `top`: Margen superior.
    - `bottom`: Margen inferior.
    - `left`: Margen izquierdo.
    - `right`: Margen derecho.

<a id="papersize"></a>
#### `paperSize`
- **Descripción**: Define el tamaño del papel para la impresión.
  - **Tipo**: Objeto con las propiedades:
    - `width`: Ancho del papel.
    - `height`: Alto del papel.

<a id="printername"></a>
#### `printerName`
- **Descripción**: Nombre de la impresora que se usará para la impresión.
  - **Tipo**: Cadena de texto.

<a id="documentación-del-objeto-data"></a>
# Documentación del Objeto `data`

El objeto `data` es una lista de acciones que especifican cómo se deben representar los datos en el documento de impresión. Cada acción puede tener un tipo y una estructura asociada dependiendo del tipo de acción.

<a id="estructura-de-data"></a>
## Estructura de `data`

Cada elemento en la lista `data` es un objeto que contiene las siguientes propiedades:

<a id="actiontype"></a>
### `actionType`
- **Descripción**: Define el tipo de acción que se llevará a cabo.
- **Tipo**: `string`
- **Valores posibles**:
  - `write-text`: Escribe texto en el documento.
  - `write-text-column`: Escribe texto en columnas.
  - `write-line`: Dibuja una línea.
  - `write-code`: Genera un código (código de barras o QR).
  - `write-image`: Inserta una imagen (Local o Internet).

<a id="bodyactiontype"></a>
### `bodyActionType`
- **Descripción**: Contiene los detalles específicos de la acción según el tipo de acción.

<a id="para-write-image"></a>
  #### Para `write-image`
  - **Tipo**: Objeto con las siguientes propiedades:
    - `value`: URL de la imagen a insertar.
    - `styles`: Configuración del estilo de la imagen.
      - **Propiedades**:
        - `size`: Tamaño de la imagen.

<a id="para-write-text"></a>
  #### Para `write-text`
  - **Tipo**: Objeto con las siguientes propiedades:
    - `value`: Texto a escribir.
    - `styles`: Configuración del estilo del texto.
      - **Propiedades**:
        - `alignment`: Alineación del texto:
          - `center`
          - `left`
          - `right`
        - `font`: Configuración de la fuente.
          - **Propiedades**:
            - `size`: Tamaño de la fuente.
            - `weight`: Peso de la fuente:
              - `bold`
              - `regular`
              - `italic`           
            - `family`: familia de la fuente:
              - `monospace`
              - `serif`
              - `sansserif`

<a id="para-write-line"></a>
  #### Para `write-line`
  - **Tipo**: Objeto con las siguientes propiedades:
    - `styles`: Configuración del estilo de la línea.
      - **Propiedades**:
        - `lineType`: Tipo de línea:
          - `solid`
          - `dash`
          - `dot`
          - `dashDot`
          - `dashDotDot`

<a id="para-write-text-column"></a>
  #### Para `write-text-column`
  - **Tipo**: Array de objetos, cada uno con las siguientes propiedades:
    - `value`: Texto a escribir en la columna.
    - `styles`: Configuración del estilo del texto.
      - **Propiedades**:
        - `alignment`: Alineación del texto:
          - `center`
          - `left`
          - `right`
        - `font`: Configuración de la fuente.
          - **Propiedades**:
            - `size`: Tamaño de la fuente.
            - `weight`: Peso de la fuente:
              - `bold`
              - `regular`
              - `italic`

<a id="para-write-code"></a>
  #### Para `write-code`
  - **Tipo**: Objeto con las siguientes propiedades:
    - `value`: Valor del código a generar.
    - `styles`: Configuración del estilo del código.
      - **Propiedades**:
        - `size`: Tamaño del código.
        - `typeGenerate`: Tipo de código a generar:
          - `barcode`
          - `qrcode`
        
<a id="ejemplo-para-el-endpoint-print"></a>
# Ejemplo para el endpoint `print`
```json
{
   "settings":{
      "margins":{
         "top":5,
         "bottom":5,
         "left":5,
         "right":5
      },
      "paperSize":{
         "width":300,
         "height":1000
      },
      "printerName":"Microsoft Print to PDF"
   },
   "data":[
      {
         "actionType":"write-image",
         "bodyActionType":{
            "value":"http://ww.goggle.com/klk.jpg",
            "styles":{
               "size":150
            }
         }
      },
      {
         "actionType":"write-text",
         "bodyActionType":{
            "value":"Titulo imprecion de prueba",
            "styles":{
               "alignment":"center",
               "font":{
                  "size":12,
                  "weight":"bold",
                  "family":"monospace"
               }
            }
         }
      },
      {
         "actionType":"write-text",
         "bodyActionType":{
            "value":"Subtitulo impresion de prueba",
            "styles":{
               "alignment":"center",
               "font":{
                  "size":10,
                  "weight":"regular",
                  "family":"serif"
               }
            }
         }
      },
      {
         "actionType":"write-text",
         "bodyActionType":{
            "value":"Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages, and more recently with desktop publishing software like Aldus PageMaker including versions of Lorem Ipsum.",
            "styles":{
               "alignment":"center",
               "font":{
                  "size":8,
                  "weight":"regular",
                  "family":"sansserif"
               }
            }
         }
      },
      {
         "actionType":"write-line",
         "bodyActionType":{
            "styles":{
               "lineType":"dash"
            }
         }
      },
      {
         "actionType":"write-text-column",
         "bodyActionType":[
            {
               "value":"Columna 1",
               "styles":{
                  "alignment":"center",
                  "font":{
                     "size":8,
                     "weight":"bold",
                     "family":"monospace"
                  }
               }
            },
            {
               "value":"Columna 2",
               "styles":{
                  "alignment":"center",
                  "font":{
                     "size":8,
                     "weight":"bold",
                     "family":"monospace"
                  }
               }
            },
            {
               "value":"Columna 3",
               "styles":{
                  "alignment":"center",
                  "font":{
                     "size":8,
                     "weight":"bold",
                     "family":"monospace"
                  }
               }
            }
         ]
      },
      {
         "actionType":"write-line",
         "bodyActionType":{
            "styles":{
               "lineType":"dash"
            }
         }
      },
      {
         "actionType":"write-text-column",
         "bodyActionType":[
            {
               "value":"Valor 1",
               "styles":{
                  "alignment":"center",
                  "font":{
                     "size":8,
                     "weight":"bold",
                     "family":"monospace"
                  }
               }
            },
            {
               "value":"Valor 2",
               "styles":{
                  "alignment":"center",
                  "font":{
                     "size":8,
                     "weight":"bold",
                     "family":"monospace"
                  }
               }
            },
            {
               "value":"Valor 3",
               "styles":{
                  "alignment":"center",
                  "font":{
                     "size":8,
                     "weight":"bold",
                     "family":"monospace"
                  }
               }
            }
         ]
      },
      {
         "actionType":"write-line",
         "bodyActionType":{
            "styles":{
               "lineType":"dash"
            }
         }
      },
      {
         "actionType":"write-code",
         "bodyActionType":{
            "value":"http://ww.goggle.com",
            "styles":{
               "size":100,
               "typeGenerate":"qrcode"
            }
         }
      },
      {
         "actionType":"write-line",
         "bodyActionType":{
            "styles":{
               "lineType":"dash"
            }
         }
      },
      {
         "actionType":"write-code",
         "bodyActionType":{
            "value":"EF10002512200",
            "styles":{
               "size":100,
               "typeGenerate":"barcode"
            }
         }
      }
   ]
}
```
