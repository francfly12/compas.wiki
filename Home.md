Un compas magnétique simple

![](https://github.com/francfly12/compas/blob/master/compas_mag_01.jpg)



Ingredients : 
- Un capteur magnétique Adafruit LSM303 ou équivalent
- Un Arduino Nano (ou un autre, tout arduino peut faire l'affaire, celui ci est plus leger et en 5V)
- Un afficheur OLED pur chinois (attention, le programme est prévu pour un Oled 128x64 avec une interface I2C ; broches SCL/SDA
- Une alim 5V, 500ma doit suffire. Pour les essais, pas besoin d alim, le port usb la fournira.

Recette :  
Cablez ensemble l arduino , l oled et le capteur. La meme alimentation 5V pour les 3 composants.
Toutes les alim sur le +5V, toutes les masses (gnd) ensemble. Mettre une capa chimique (10 Uf, ou plus) en parallele sur l alim pour le filtrage.
La broche A4 de l arduino sur SDA.
La broche A5 sur SCL.

Connecter l Arduino au PC, chargez le code. Ça doit fonctionner.
Attention, le capteur est très sensible aux courants magnétiques qui passent a proximité. éloignez le au moins de 10 cm de toute perturbation électromagnétique.

Le code fonctionne. Il y a mieux, on pourrait encore optimiser l affichage pour plus de fluidite, mais c est deja ca!
Si vous avez un afficheur different, regardez dans U8Glib comment choisir un autre driver.
Si vous voulez embarquer ce circuit dans un avion, mettez en plus une alim avec lipo. Les circuits tout fait existent.
Vous aurez en finale un compas d une cinquantaine de grammes.
On doit pouvoir faire un circuit identique en 3,3V, le capteur admet les deux tensions, 5V et 3,3V.
Si le montage ne fonctionnait pas tel que, essayer d ajouter 2 résistances "pull up" de 4,7 K sur SDA et SCL.

![](https://github.com/francfly12/compas/blob/master/compas%20fritzling_sch%C3%A9ma.png)

![](https://github.com/francfly12/compas/blob/master/compas%20fritzling_bb.png)

[Video You tube](https://www.youtube.com/watch?v=jAMQ-1KUYG0&feature=youtu.be)
