# Oceanska oluja - 3D Animacija

Ovaj repozitorij sadrži datoteke projekta "Oceanska oluja", izrađenog u sklopu kolegija. Riječ je o 3D animaciji napravljenoj u programu Blender koja prikazuje ribarski brod zahvaćen snažnom olujom na otvorenom moru. 

## Opis projekta
Cilj projekta bio je kreirati realističan, dramatičan prikaz beskrajnog oceana i vremenskih neprilika. Fokus je stavljen na atmosferu straha, neizvjesnosti i nemoći koju stvaraju kiša, grmljavina, snažni vjetrovi i veliki valovi. Glavni alat korišten za generiranje i animaciju mora je Blenderov ugrađeni `Ocean Modifier`.

## Korištene tehnologije i alati
* **Softver:** Blender (verzija 3.x / 4.x)
* **Render engine:** Cycles
* **Glavni alati:** Ocean Modifier, Shader Editor (Principled BSDF), Volume Scatter (za maglu).

## Ključne funkcionalnosti i proces izrade
* **Simulacija mora:** Korišten je `Ocean Modifier` za generiranje valova (Choppiness, Wind Velocity) i animiranje kretanja (Time parametar).
* **Materijali:** Voda je napravljena pomoću `Principled BSDF` shadera uz prilagodbu prozirnosti (Transmission) i indeksa loma svjetlosti (IOR). 
* **Pjena:** Integrirana korištenjem `Foam` opcije unutar Ocean Modifiera, te povezana preko `Attribute` čvora u Shader Editoru.
* **Atmosfera:** Korišten `Volume Scatter` za kreiranje guste magle i dramatične, olujne rasvjete s glavnim izvorom svjetlosti (`Sun Light`).

## Vanjski resursi (Assets)
Kako bi se upotpunila scena, korišteni su sljedeći besplatni resursi:
* **Brod:** [Preuzeto s Fab.com](https://www.fab.com/listings/d9f54015-6ca4-4a51-91d2-c80bb16316bf)
* **Zvučni efekti (ocean i oluja):** [Pixabay Sound Effects](https://pixabay.com/sound-effects/search/ocean%20sfx/)

## Upute za pokretanje
1. Preuzmite repozitorij i otvorite datoteku `Oceanska_oluja.blend` u programu Blender.
2. Provjerite je li Render Engine postavljen na **Cycles**.
3. Za pregled materijala i rasvjete, prebacite se na *Rendered Viewport Shading*.
4. Za renderiranje animacije, idite na `Render > Render Animation` (preporučuje se uključiti *Denoising* zbog Volume Scatter magle).

---
**Autorica:** Marina Marenjak
