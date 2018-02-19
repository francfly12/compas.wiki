Un compas magnetique simple

Ingredients : 
- Un capteur magnetique Adafruit LSM303 ou equivalent
- Un Arduino Nano (ou un autre, tout arduino peut faire l'affaire)
- Un afficheur OLED pur chinois (attention, le prog est prévu pour un Oled 128x64 avec une interface I2C ; broches 
(SCL/SDA)
- Une alim 5V, 500ma doit suffire. Pour les essais, pas besoin d alim, le port usb la fournira.
Recette :+1:  
Cablez ensemble l arduino , l oled et le capteur. La meme alimentation 5V pour les 3 composants.
Toutes les alim sur le +5V, toutes les masses (gnd) ensemble. Mettre une capa chimique (10 Uf, ou plus) en parallele sur l alim pour le filtrage.
La broche A4 de l arduino sur SDA.
La broche A5 sur SCL.

Connecter l Arduino au PC, chargez le code. Ca doit fonctionner.
Attention, le capteur est tres sensible aux courants magentiques qui passent a proximite. eloignez le au moins de 10 cm de toute perturbation electromagnetique.

Le code fonctionne. Il y a mieux, on pourrait encore optimiser l affichage pour plus de fluidite, mais c est deja ca!
Si vous avez un afficheur different, regardez dans U8Glib comment choisir un autre driver.
