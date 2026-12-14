---
title: Habilitar la restricción de frecuencia para una campaña de AJO
description: La restricción de frecuencia en Adobe Journey Optimizer se aplica en el nivel de oferta individual y se basa en la captura de eventos tanto de impresión como de clic de la oferta. Esto requiere el seguimiento de los eventos decisioning.propositionDisplay y decisioning.propositionInteract mediante el SDK web de Adobe y su asignación a un esquema de evento de experiencia XDM actualizado en Adobe Experience Platform.
feature: Decisioning
role: User
level: Beginner
doc-type: Tutorial
last-substantial-update: 2026-01-21T00:00:00.000Z
jira: KT-18526
exl-id: 34027499-0037-4ea1-813b-51be15eafe24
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
source-wordcount: '230'
ht-degree: 100%
---
# Habilitar la restricción de frecuencia para una campaña de AJO

Para aplicar la restricción de frecuencia a las ofertas, complete los siguientes pasos:

## Actualice el esquema del evento

* Actualice el esquema de evento existente añadiendo el grupo de campos como se muestra
* ![event-schema](assets/schema.png)

## Actualizar la restricción de frecuencia de la oferta


* ![oferta](assets/offer-capping.png)

## Añadir el token de seguimiento a la oferta

Editar la política de decisión utilizada en la campaña añadiendo una oferta de reserva
![reserva](assets/fallback.png)

El trackingToken y el ItemID se pueden añadir haciendo clic en el icono de política de decisión en la navegación izquierda y explorando en profundidad el árbol de decisiones para seleccionar el itemID y el trackingToken.

Añada el ID del elemento y el token de seguimiento al div que contiene la oferta, como se muestra a continuación
![id-and-tracking-token](assets/id-and-tracking-token.png)

Esto garantiza que cada oferta renderizada incluya un data-tracking-token, lo cual es esencial para un seguimiento preciso de los eventos de impresión y clics.


Active la campaña modificada.


## Envío de eventos de impresión y seguimiento

Modifique el código JavaScript existente para capturar y enviar eventos de impresión e interacción de ofertas a Adobe Experience Platform mediante el SDK web de Adobe. Consulte el [código de ejemplo proporcionado aquí.](capture-impression-click-events.md)
