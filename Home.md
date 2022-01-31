# Julkiset ja yksityiset osoitteet
Julkinen (public) IP-osoite ostetaan operaattorilta. Yksityisiä (private) IP-osoitteita saa käyttää kuka tahansa. Sama osoite voi olla.
Useammalla käyttäjällä samanaikaisesti. siksi näitä osoitteita ei voi käyttää internet-liikenteessä.

## Yksityisiä eli intranet-osoitteet

| Luokka | osoitemäärä / verkko | Alue | Maski |
|---|---|---|---|
A | n.16 milj. | 10.0.0.0 - 10.255.255.255 | 255.0.0.0 (/8)
B | n. 65 000| 172.16.0.0 - 172.31.255.255 | 255.255.0.0 (/16)
C | n. 250 | 192.168.0.0 - 192.168.255.255 | 255.255.255.0 (/24)

Intranet-osoitteesta tulevaa tai niihin menvää liikeb´nnetä ei saa välittää internetissä. Operaattorien runkoreitittimien on hylättävä kaikki paketit, joissa on lähettäjänä tai vastaanottajan jokin em. intranet-osoite.

## Osoitteenkääntöpalvelu

Intranet-osoitteita käytettän organisaatioiden sisäisissä verkoissa. Kun liikenne mnenee internettiin, yksityinen osoite vaihdetaan julkiseksi osoitteeksi Network Address Translation -palvelussa (NAT).


![NAT-palvelu](https://github.com/Vaatinenjohannes/TADokumentaatio/blob/main/docs/pictures/Nat-palvelu.png)

| Alkuperäinen lähettäjä | Alkuperäinen lähetyskortti | Alkuperäinen vastaanottaja | Alkuperäinen v:ottoportti | Muunnettu lähettäjä | Muunnettu lähettäjän portti |
|---|---|---|---|---|---|
| 
