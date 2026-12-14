---
title: Implementación de la restricción de frecuencia en ofertas de Adobe Journey Optimizer (AJO) enviadas mediante AJO Decisioning
description: Este tutorial amplía una implementación existente de Adobe Journey Optimizer (AJO) al habilitar la restricción de frecuencia en las ofertas servidas mediante AJO Decisioning. Describe cómo capturar los eventos de impresión e interacción utilizados en la restricción de frecuencia.
feature: Decisioning
role: User
level: Beginner
doc-type: Tutorial
last-substantial-update: 2026-01-21T00:00:00.000Z
jira: KT-18526
exl-id: ae74485f-9ea1-428d-9c07-5db0c5cf93fb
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
source-wordcount: '214'
ht-degree: 100%
---
# Implementación de la restricción de frecuencia en ofertas de Adobe Journey Optimizer (AJO) enviadas mediante AJO Decisioning

Este tutorial muestra cómo aplicar la restricción de frecuencia a las ofertas en Adobe Journey Optimizer para controlar con qué frecuencia ven los usuarios la misma oferta a lo largo del tiempo.

En este tutorial se da por hecho que ya ha configurado una campaña de AJO siguiendo el [tutorial sobre la personalización de ofertas basadas en las condiciones meteorológicas](https://experienceleague.adobe.com/es/docs/journey-optimizer-learn/personalizing-offers-with-real-time-weather-data/introduction)

Mediante la captura de los eventos decisioning.propositionDisplay y decisioning.propositionInteract a través del SDK web de Adobe y su asignación a esquemas XDM en Adobe Experience Platform (AEP), Adobe Journey Optimizer puede rastrear con precisión las impresiones e interacciones de ofertas, lo que permite habilitar la restricción de frecuencia para limitar cuántas veces se muestra una oferta a un usuario.

## Requisitos previos para este tutorial

Antes de continuar, asegúrese de tener una campaña válida de Adobe Journey Optimizer que utilice Decisioning y que sirva activamente ofertas a una superficie web.

Este tutorial presupone que el envío de ofertas ya funciona y se centra exclusivamente en configurar y validar el comportamiento de la restricción de frecuencia.




