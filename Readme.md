#  Base de Dades per a una Perruqueria 


##  Descripció del projecte

Aquest projecte consisteix en el disseny complet d'una base de dades relacional per a la perruqueria Bob Boutique S.L. L'objectiu és substituir el sistema actual basat en Excel i llibretes per una solució estructurada, escalable i normalitzada.

El projecte inclou:
- Entrevista de requisits amb la propietària del negoci
- Enunciat formal del sistema
- Disseny del schema relacional complet
- Justificació de les formes normals (FN)
- Recomanació d'infraestructura de servidor


##  Autors

- Neil Pellisser Castillo  
- Eduard Fabian Neferu  
- Teo Carrero Valls  
- Hector Heredia Sempere  



## Context del negoci

Bob Boutique S.L. és una perruqueria amb un únic local que vol digitalitzar la seva gestió. Compta amb tres empleades (gerente + tècnica colorista + estilista junior) i ofereix serveis de tall, tint, mechas, tractaments i peinats, a més de venda de productes i entregues a domicili.


## Tecnologies i eines

- Modelatge: Disseny relacional amb entitats, relacions i taules intermèdies
- Normalització: 1FN, 2FN, 3FN aplicades a totes les taules
- Infraestructura recomanada: Servidor cloud (SaaS/PaaS) per a negoci petit/mitjà
- Eines de disseny: Diagrama entitat-relació (ER), schema SQL


## Schema de la base de dades

### Taules principals


Persona (ID_Persona, Nom, Cognom1, Cognom2)
Client (ID_Persona FK, Telefon, correu_electronic, data_registre, preferencia)
Empleada (ID_Persona FK, Rol, Especialitat, Horari, fixatge_entrada, fixatge_sortida)
Proveidor (ID_Persona FK, Telefon, correu_electronic, adreça, marca)

Producte (cod_barres, marca, mida, preu_compra, preu_venda, IVA, data_caducitat)
Versio (num_versio, data_llançament)

Servei (ID_servei, Nom, Categoria, Preu, durada)
Tint (ID_Servei FK, Color)
Tall (ID_Servei FK, tipus_tall)
Tractament (ID_Servei FK, tipus_tractament, Durada)

Cita (ID_cita, ID_Persona FK, ID_servei FK, data, hora)
Factura (ID_factura, preu, forma_pagament)
Entrega (Adreça, historial_cites, serveis_rebuts, compres, data_ultima_entrega, vehicle_utilitzat)

Aparell (ID_Aparell, nom, marca, data_compra, estat)
Manteniment (num_manteniment, cost)
Inventari (ID_inventari, Data, Quantitat)


### Taules intermèdies (relacions N:M)

Client_Entrega (ID_Persona FK, Adreça FK)
Factura_Servei (ID_factura FK, ID_servei FK)
Aparell_Servei (ID_Aparell FK, ID_servei FK)
Client_Cita (ID_Persona FK, ID_cita FK)
Empleada_Cita (ID_Persona FK, ID_cita FK)
Empleada_Proveidor (ID_Persona_Empleada FK, ID_Persona_Proveidor FK)
Venta (cod_barres FK, ID_Persona_Empleada FK, ID_Persona_Client FK)
Producte_Versio (cod_barres FK, num_versio FK)
Compra (ID_Persona_Proveidor FK, cod_barres FK)
Inventari_Producte (ID_inventari FK, cod_barres FK)


##  Entitats principals i atributs destacats

###  Clients
- Nom, cognoms, telèfon, correu, data de registre, preferències
- Programa de fidelització: Bàsic / Or / Premium
- Historial de serveis, compres i data de l'últim servei

###  Productes
- Codi de barres, marca, mida, preu de compra/venda, IVA, data caducitat
- Variants per mida (ex: 250 ml / 500 ml / 1 L del mateix producte)
- Categories: Cabell (xampús, màscares, tints...) · Pell · Ungles

### Serveis
- Talls, tints, mechas, rentats, peinats, tractaments, paquets combinats
- Herència: Tint (color), Tall (tipus), Tractament (tipus + durada)

###  Cites
- Data, hora, client, empleada assignada, servei, preu final, mètode de pagament
- Estats: pendent / confirmada / realitzada / cancel·lada

###  Entregues a domicili
- Client, adreça, empleada que reparteix, vehicle, productes, import, firma digital
- Vehicle: matrícula, model, quilometratge, ITV, assegurança

###  Inventari
- Moviments d'estoc: entrades per compra, sortides per venda/ús intern, ajustos per caducitat, pèrdues


## Infraestructura recomanada

Per a un negoci, es recomana un servidor cloud senzill:

- Accés des de qualsevol dispositiu del negoci
- Còpies de seguretat automàtiques
- Sense necessitat de manteniment de maquinari propi
- Escalable si s'obren nous locals en el futur
- Cost econòmic per a un negoci petit/mitjà


##  Normalització

Totes les taules del disseny compleixen les tres primeres formes normals:

- 1FN: Tots els atributs contenen valors atòmics, sense grups repetits
- 2FN: Cada atribut no clau depèn completament de la clau primària (cap dependència parcial)
- 3FN: Cap atribut no clau depèn d'un altre atribut no clau (cap dependència transitiva)

La clau primària de cada taula és l'element que garanteix la unicitat dels registres i del qual depenen funcionalment tots els altres atributs.


## Conclusions

El disseny permet al local gestionar de forma centralitzada tots els aspectes del negoci: des de la fitxa de cada client fins al control d'estoc, passant per la gestió de cites, facturació i entregues. L'arquitectura en cloud facilita que el negoci pugui créixer (nous locals, nous empleats) sense canviar l'estructura de la base de dades.
