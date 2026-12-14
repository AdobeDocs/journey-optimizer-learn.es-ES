---
title: Probar la solución
description: Cree una página web sencilla para capturar eventos de impresión y clics en las ofertas.
feature: Decisioning
role: User
level: Beginner
doc-type: Tutorial
last-substantial-update: 2025-07-18T00:00:00.000Z
recommendations: noDisplay, noCatalog
jira: KT-18526
exl-id: 6b6c66d3-218d-4f5b-adb0-a2eca05989ab
product_v2:
  - id: cb954087-f4fc-4456-afb9-e939cabcdc79
    internal-label: Journey Optimizer
feature_v2:
  - id: a984631b-2bae-4860-9b15-69c41a799dcb
    internal-label: APIs and SDKs
subfeature_v2:
  - id: a7a194a0-75e2-4913-8a83-14714fbf68e6
    internal-label: Decisioning API
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: d4f3ee0d644b4f962763e6807f014efe132a9a05
workflow-type: ht
source-wordcount: '241'
ht-degree: 100%
---
# Probar la solución

## Implementar los recursos de muestra

Si no tiene Node.js instalado, descargue e [instálelo desde aquí](https://nodejs.org/)

Compruebe la instalación ejecutando:

`node -v`

`npm -v`

## Configure la carpeta del proyecto

Cree un nuevo directorio para la aplicación de ejemplo con los siguientes comandos:

`mkdir frequency-capping `

`cd frequency-capping `

## Inicialice el proyecto

`npm init -y`

## Instale los marcos de trabajo necesarios

`npm install express`

## Copie archivos de recursos

* Descomprima y coloque el contenido de [server.zip](assets/server.zip) en la carpeta `frequency-capping`.
* Extraiga el contenido de [public.zip](assets/public.zip) en la carpeta “frequency-capping”

## Actualice la URL de superficie en el archivo JavaScript

Abra `frequency-capping.js` ubicado en `public\scripts` y actualice la propiedad de superficies para que coincida con la configuración de canal utilizada en la campaña

## Inicie el servidor de Node.js

Vaya a la carpeta `c:\frequency-capping`. Ejecute el comando `node server.js` para iniciar el servidor Node.js en el puerto 3000


## Actualice la propiedad de etiquetas de Adobe Experience Platform

Abra el archivo `frequency-capping.html` ubicado en la carpeta `public` en un editor de texto y reemplace la etiqueta script por la etiqueta script de su propiedad de etiquetas de Adobe Experience Platform creada en el paso anterior de este tutorial. Asegúrese de guardar el archivo

```
<script src="https://assets.adobedtm.com/AEM_TAGS/launch-ENabcd1234.min.js" async></script>
```

## Interactuar con las ofertas

* Abra la [página web](http://localhost:3000) en su explorador favorito.
* Interactuar con la oferta
* Actualizar la página
* Según las reglas de restricción de frecuencia, debería ver una nueva oferta

## Ver el informe

* Inicie sesión en Journey Optimizer
* Vaya a Administración de recorrido -> Campañas
* Haga clic en la campaña y, a continuación, seleccione el informe correspondiente en el menú de informes.
