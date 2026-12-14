---
title: Captura de eventos de impresión e interacción
description: Capture eventos de impresión e interacción y prepare los datos para la creación de informes dentro de Journey Optimizer.
feature: Decisioning
role: User
level: Beginner
doc-type: Tutorial
recommendations: noDisplay, noCatalog
last-substantial-update: 2025-07-18T00:00:00.000Z
jira: KT-18526
exl-id: 7e6014b5-c5a6-467b-8e31-58c5d966464c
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
source-wordcount: '472'
ht-degree: 100%
---
# Captura de eventos de impresión e interacción

Para habilitar la creación de informes sobre impresiones y clics de ofertas desde AJO Decisioning, se deben configurar los siguientes componentes:
>[!NOTE]
>
> Estos requisitos previos ya se completaron en la sección Crear esquema y conjunto de datos del [tutorial anterior](https://experienceleague.adobe.com/es/docs/journey-optimizer-learn/personalizing-offers-with-real-time-weather-data/create-schema-and-dataset)

## &#x200B;1. Conjunto de datos en Adobe Experience Platform (AEP)

- Un conjunto de datos basado en un esquema **ExperienceEvent de XDM**.

El esquema debe incluir el grupo de campos `Web Details` que captura la URL de la página, el referente, etc.

## &#x200B;2. Configuración de la secuencia de datos

- Debe crearse una **secuencia de datos** en Adobe Experience Platform.
- Esta secuencia de datos debe vincularse al conjunto de datos configurado anteriormente para garantizar que todos los eventos del SDK web se ingieran correctamente en el destino adecuado.

## &#x200B;3. Propiedad de etiquetas de Adobe Experience Platform

- Extensión del SDK web de AEP configurada para utilizar la secuencia de datos creada en el paso anterior.
- Servicio de Experience Cloud ID configurado
- Se añade un elemento de datos denominado ECID a la propiedad
- Se implementa en el sitio donde se renderizan las ofertas.


Para habilitar la creación de informes sobre el rendimiento de las ofertas, el primer paso es capturar cuándo se muestran las ofertas (impresiones) y cuándo se hace clic en ellas (interacciones). Estos eventos proporcionan la base para medir la participación, calcular las tasas de clics y analizar la eficacia de las ofertas en Adobe Experience Platform.

La función alloy(&quot;sendEvent&quot;) se utiliza para registrar las interacciones del usuario con las ofertas devueltas por Adobe Journey Optimizer (AJO).

La carga útil de sendEvent captura las interacciones con ofertas al incluir el tipo de evento (decisioning.propositionDisplay para impresiones o decisioning.propositionInteract para clics), un ID de evento único, una marca de tiempo y la identidad del usuario (identityMap). También incluye la lista de ofertas (propuestas) mostradas o en las que se ha hecho clic, junto con tokens de seguimiento para garantizar una atribución precisa. Esta estructura permite la creación de informes y la optimización del rendimiento de las ofertas personalizadas en Adobe Journey Optimizer.

Se capturan dos tipos de eventos de interacción:

## Evento de impresión

Se produce una impresión cuando se renderiza una oferta en la página y se vuelve visible para el usuario. El seguimiento del evento se realiza mediante el tipo de evento decisioning.propositionDisplay.


```javascript
 alloy("sendEvent", {
            xdm: {
              _id: generateUUID(),
              timestamp: new Date().toISOString(),
              eventType: "decisioning.propositionDisplay",
              identityMap: {
                    ECID: [{
                      id: _satellite.getVar("ECID"),
                      authenticatedState: "authenticated",
                      primary: true
                    }]
                  },
              _experience: {
                decisioning: {
                  propositionEventType: {
                    display: 1
                  },
                    propositionAction: {
                            id: offerId,
                            tokens: [trackingToken]
                  },
                  
                   propositions: window.latestPropositions
                  
                }
              }
            }
          });
        }
```

## Interacción de oferta

Se registra una interacción cuando un usuario hace clic en una llamada a la acción (CTA) dentro de la oferta renderizada. El seguimiento del evento se realiza mediante el tipo de evento decisioning.propositionInteract.

```javascript
alloy("sendEvent", {
                xdm: {
                  _id: generateUUID(),
                  timestamp: new Date().toISOString(),
                  eventType: "decisioning.propositionInteract",
                  identityMap: {
                    ECID: [{
                      id: _satellite.getVar("ECID"),
                      authenticatedState: "ambiguous",
                      primary: true
                    }]
                  },
                  _experience: {
                    decisioning: {
                      propositionEventType: {
                        interact: 1
                      },
                      propositionAction: {
                        id: offerId,
                        tokens: [trackingToken]
                      },
                       propositions: window.latestPropositions
                    }
                  }
                }
              })
```

Incluir propuestas en los eventos de clic e impresión es esencial para la creación precisa de informes de ofertas en Adobe Journey Optimizer. Estas propuestas representan las ofertas exactas que se presentaron al usuario, lo que permite a Adobe atribuir las interacciones del usuario (por ejemplo, impresiones o clics) a las decisiones específicas tomadas por el sistema.

Cada oferta dentro de una propuesta incluye un token de seguimiento, que es un identificador único generado por Adobe. Este token debe pasarse exactamente como se recibió (sin modificaciones) en el evento de clic o impresión correspondiente. Los tokens de seguimiento coincidentes garantizan que Adobe pueda asociar con precisión la acción del usuario con la decisión de oferta correcta, lo que permite la creación de informes posteriores y la optimización basada en IA.
