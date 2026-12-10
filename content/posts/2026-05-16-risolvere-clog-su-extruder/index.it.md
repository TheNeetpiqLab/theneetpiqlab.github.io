---
title: "Risolvere un blocco all'estrusore di una stampante 3D"
description: "Nello specifico, come risolvere un clog all'estrusore di una Artillery SW X4 Plus S1."
date: 2026-05-16
slug: "fixing-clog-in-extruder"
comments: false
coverCard: "A"
categories:
- 3D-Print
tags:
- lessons-from-field
---

Dopo aver fatto manutenzione alla stampante e aver stampato per alcune ore, ad un cambio filamento noto che l'estrusore non carica il filamento. Provo a capire il problema ma un po' per mancanza di tempo, un po' per il fastidio di dover nuovamente risolvere un problema di stampa, abbandono la stampante.

E per una quindicina di giorni non la tocco più. Lo so, non si dovrebbe fare. Ma con le stampanti 3D mi capita. Conto di migliorare e di non farmi più prendere dallo sconforto per così tanto tempo.

Fatto sta che domenica scorsa decido che voglio vedere funzionare nuovamente quella stampante. Quella con il più grande volume di stampa tra quelle che possiedo.

La [Artillery SideWinder X4 Plus S1](https://www.youtube.com/watch?v=19yOoCUahn8), una stampante 3D FDM di grande formato e ampio volume di stampa (300x300x400 mm), con [Klipper](https://www.klipper3d.org/) come firmware, guide lineari sugli assi X e Y e un estrusore direct drive dual gear con hotend in ottone.

![Artillery SideWinder X4 Plus S1](artillery-sw-x4-plus.jpg "Artillery SideWinder X4 Plus S1")


Cerco quindi su YouTube un video che descriva come smontare e ripulire l'estrusore della stampante.

E trovo il video giusto:

 {{< youtube id="C9Nihv0KN9Y" >}}Artillery Sidewinder X4 Series | Extruder Clog Troubleshooting Guide{{< /youtube >}}

Me lo guardo un paio di volte e poi provo a riprodurre il tutto sulla stampante.

So che avrei dovuto fare le foto dei vari passi, ma me ne sono dimenticato perchè totalmente impegnato nelle varie operazioni. Quindi ho realizzato la sequenza fotografica prendendo degli screenshot dal video in questione.

Svito le due viti a lato della testina di stampa e rimuovo la copertura.

![Rimozione della cover](01-remove-the-cover.png "Rimozione della cover")

Svito le due viti sul motore dell'estrusore e lo rimuovo.

![Rimozione del motore dell'estrusore](02-remove-the-motor.png "Rimozione del motore dell'estrusore")

Svito le viti che tengono il blocco estrusore e hotend e li sgancio dal supporto.

![Sgancio blocco extruder](03-detach-the-extruder.png "Sgancio blocco extruder")

Svito le due viti che tengono uniti l'estrusore al blocco hotend.

![Divido blocco estrusore da blocco hotend](04-take-out-the-extruder-part.png "Divido blocco estrusore da blocco hotend")

Apro l'estrusore.
![Apertura dell'estrusore](05-opening-the-extruder-part.png "Apertura dell'estrusore")

Estraggo l'ingranaggio dell'estrusore.

![Estrazione ingranaggio estrusore](06-take-off-the-gear.png "Estrazione ingranaggio estrusore")

Rimuovo residui di filamento incastrati nell'estrusore

![Pulizia dell'estrusore](07-clean-the-extruder.png "Pulizia dell'estrusore")

Allento la vite che tiene in sede l'hotend.

![Allentare vite dell'hotend](08-loosen-hotend-screw.png "Allentare vite dell'hotend")

Estraggo l'hotend e rimuovo eventuali pezzi di filamento rimasti incastrati al suo interno.

![Estrazione dell'hotend](09-extract-the-hotend.png "Estrazione dell'hotend")

Porto la temperatura dell'hotend a 200 gradi e rimuovo eventuali depositi di filamento con l'ago per la pulizia dell'hotend presente nel kit per la manutenzione della stampante

![Pulizia dell'hotend](10-clean-the-hotend.png "Pulizia dell'hotend")


A questo punto dovrei aver rimosso ogni residuo di filamento dall'estrusore e dall'hotend. Rimonto tutto nell'ordine inverso e provo la stampa di un primo layer per capire se ci sono da fare delle configurazioni sul livellamento del piatto e lo z-offset.

Per verificare il livellamento del piatto e il comportamento dell'hotend eseguo la stampa di un primo layer 100x100x0.2 mm.

Il risultato di 4 stampe fatte in momenti successivi, con vari aggiustamenti tra una stampa e l'altra.

![Stampa di test del primo layer](first-layer-calibration-02.jpg "Stampa di test del primo layer")

Il primo test (1) mostra degli spazi tra una linea di filamento e l'altra. Quindi eseguo un allineamento automatico del piatto e lancio la calibrazione dell'input shaping.
Dopo queste due procedure, stampo il secondo test (2). Va meglio ma nella parte centrale ci sono ancora degli spazi tra le linee di filamento.
A questo punto eseguo la calibrazione dello z-offset. Dopo questa calibrazione arrivo al terzo test (3). Le linee di filamento sono ben unite tra loro ma ci sono ancora dei difetti. Mentre sta stampando il terzo test modifico lo z-offset per migliorare il risultato della stampa. E finalmente al quarto test (4) ottengo un risultato per me soddisfacente.


ooOOoo