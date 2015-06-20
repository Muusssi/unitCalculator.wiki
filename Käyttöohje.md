<h3>Pikaohje ja esimerkkejä</h3>

UnitCalculator on muuten tavallinen laskin, mutta erityisominaisuutenaan se käsittelee laskutoimituksia yksiköiden kera. Laskin käsittelee yhteen-, vähennys-, jako- ja kertolaskuja sekä kokonaisluku potensseja. Laskutoimituksissa voi siis käyttää erilaisia suureita ja yksiköitä. Tämän lisäksi laskin tuntee useita erilaisia luonnonvakioita.
<pre>
(4+3-2*(4.5/-1.5))^2
= 169
15m + 8ft - 0.8km
= -782.5616 m
-------------
36km/15min
= 40 m|s
</pre> 

Hydrostaattinen paine 15m syvyydessä:
<pre> 
1000kg|m3 * g * 15m
=147099.75 Pa
</pre> 
Huomaa että yksiköissä eksponentti merkitään perään numerona (pinta-ala <code>m2</code>) ja yksiköissä käytetään yksiselitteisyyden vuoksi '|'-merkkiä '/'-merkin sijasta, jottei se sekoittuisi muuten laskutoimituksessa esiintyviin jakomerkkeihin. Esim. kiihtyvyys<code>m|s2</code>


Tuloksia voi tallentaa muuttujiin ja edellisen laskun tulos on muuttujassa <code>ans</code>.
<pre>
matka=15nmi
Variable: matka
=27780 m
-------------
nopeus=7kn
Variable: nopeus
=3.6008 m|s
-------------
matka_aika=matka/nopeus
Variable: matka_aika
=7714.95223283714730059986669628971339702288380359920017773828038213730282159520106643 s
-------------
</pre>
Laskenta on yleisesti ottaen eksaktia, mutta jakolaskun tulos pyöristetään sadan desimaalin tarkkuuteen.


Vakioiden, yksiköiden ja muuttujien tietoja voi tarkastella kirjoittamalla niiden nimi tai lyhenne. Luettelot tunnetuista yksiköistä ja suureista löytyvät [täältä](Suureet ja yksiköt)
<pre>
oz
Unit of mass: oz - ounces
1 oz = 0.0283495 kg
-------------
g
Constant: g - normal gravitational acceleration
=9.80665 m|s2
Unit of mass: g - gram
1 g = 0.001 kg
-------------
</pre>
Jos jokin mielestäsi tärkeä yksikkö puuttuu se voidaan helposti lisätä.

Yksikkö muunnoksia voi tehdä kahden laisia.
Tiettyyn yksikköön muuttaminen tapahtuu kirjoittamalla laskun perään <code>:tulosyksikkö</code>
<pre>
1m|s:km|h
= 3.6 km|h
-------------
15mi:km
= 24.14016 km
</pre>
Jos taas halutaan esittää tulos kaikissa suureen yksiköissä jätetään tulosyksikkö määrittelemättä.
<pre>
1cup:
Variable: var
= 0.0002365 m3
= 0.2365 l
= 0.001487540199751804074916675734 bbl
= 0.062476686817709670704272084518 gal
= 0.052022704335943927223646155863 gal_uk
= 0.008351932421742569781896259464 cu_ft
= 14.432119001211931853547860323939 cu_in
= 0.000309330304468652283832070136 cu_yd
= 1 cup
= 0.41622668074621612108412530799 pints
= 0.499894314098499260198689494821 pints_us
</pre>


<h3>Syntaksi</h3>
Numeroita tulkitaa melko vapaasti. Sekä ',' että '.' tulkitaan desimaalierottimiksi.
<code>2.7 + 2,7 = 5.4</code>
Lukuja voi syöttää myös eksponentti muodossa: <code>c = 2.99792458E8 m|s = 2.99792458e8 m|s</code>
<pre>
Constant: G - gravitational constant
=66.7259E-12 Nm2|kg2
</pre>

Yksiköiden ja muuttujien nimet tulee kirjoittaa yhteen muuten ne tulkitaan eri yksiköiksi.
Koska samat merkinnät voivat tarkoittaa sekä muuttujaa että yksikköä, niin eri tilanteissa sama nimi tulkitaan tilanteen mukaan. Esim g tarkoittaa joko grammaa tai normaalia gravitaatio kiihtyvyyttä.
<pre>
1g
Variable: var
=0.001 kg
-------------
1*g
=9.80665 m|s2
</pre>

Jos muuttuja on yksikötön voidaan sille asettaa yksikkö.
<pre>
3.6
Variable: var
3.6
-------------
v = ans km|h
Variable: v
=1 m|s
</pre>






