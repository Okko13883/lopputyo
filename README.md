Git-lopputyö

Tässä repossa harjoittelen Gitin ja GitHubin käyttöä VS Coden Source Control -paneelilla ilman terminaalikomentoja.

Mitä tein?
-Loin GitHubiin repositorion ja kloonasin sen VS Codella
-Lisäsin README.md-tiedoston ja kirjoitin projektin kuvauksen
-Tein yli 5 commitia Source Control -paneelin kautta
-Loin feature-haaran feature/esittely, tein siihen muutoksia ja yhdistin sen mainiin
-Aiheutin merge-konfliktin tiedostoon konflikti.txt muuttamalla samaa riviä kahdessa haarassa ja ratkaisin sen valinnalla Accept Both Changes
-Käytin Push- ja Pull-toimintoja: pushasin commitit GitHubiin ja hain GitHubin verkkosivulla tekemäni muutoksen koneelle
-Tein haaran feature/pull-request-demo, loin siitä Pull Requestin GitHubissa ja mergasin sen päähaaraan

Mitä opin?
## Mitä opin?
Opin, että haara on erillinen kopio projektista, jossa voi tehdä muutoksia
sotkematta mainia. Kun muutokset toimivat, haara yhdistetään mainiin.

Merge-konflikti syntyi, kun muutin samaa riviä tiedostossa `konflikti.txt`
sekä mainissa että feature-haarassa. Git ei osannut valita kumpi on oikein,
joten VS Code näytti molemmat versiot. Ratkaisin konfliktin valitsemalla
Accept Both Changes, tallensin tiedoston ja tein siitä commitin.

Commit tallentaa muutokset vain omalle koneelle, ja push vie ne GitHubiin.
Pull tekee päinvastoin ja hakee GitHubin muutokset koneelle.

Helppoa oli commitointi, kun opin että tiedosto pitää ensin lisätä
plus-painikkeella. Vaikeinta oli merge-konfliktin ymmärtäminen ja se,
että pysyin oikeassa haarassa. Yksi commit meni väärään tiedostoon, ja
yhden commit-viestin korjasin Commit (Amend) -toiminnolla ennen pushia.

Seuraavalla kerralla tarkistaisin ennen jokaista commitia, missä haarassa
olen ja mitä tiedostoja commitoin, ja kirjoittaisin commit-viestit heti
kunnolla.

Okko Kuustenmaa  2608095
