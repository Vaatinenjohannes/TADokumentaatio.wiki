# Nimipalvelut
Käyttäjää ajatellen on helpompaa, että koneilla ja verkoilla on nimet. Datasiirrossa tarvitaan kuitenkin osoite: Internetin sisällä IP-osoite ja koneen omassa lähiverkossa lisäksi MAC-osoite. Kun IP-osoite on saatu selville, koneen käyttämä MAC-osoite saadaan selville **ARP-kyselyn** avulla. 

Tärkein nimipalveluista on Domain Name Services (DNS).

## DNS-palvelu
DNS-palvelu toimi kolmen eri tekniikan sekamuotona.

### Iteratiivinen kysely

![Iteratiivinen nimikysely](https://github.com/Vaatinenjohannes/TADokumentaatio/blob/main/docs/pictures/Interatiivinenkysely.png)

1. -7. kysytään kohteen IP-osoitetta nimen perusteella: `www.ibm.com. mikä on IP-osoite?`
2. Kysy juuresta. palautetaan juuripalvelinten IP-osoitteet (tallennettu palvelimen `root hint` -asetukseen)
4. kysy .com-päätteistä vastaavilta nimipalvelimelta, palautetaan niiden IP-osoitelista
6. Kysy .ibm:n nimipalvelimilta, palautetaan lista ibm:n julkisista nimipalvelimista
8. Lopullinen vastaus: www.ibm.com + lista sen käyttämistä IP-osoitteista 

### Rekursiivinen kysely

![Rekursiivinen kysely](https://github.com/Vaatinenjohannes/TADokumentaatio/blob/main/docs/pictures/Rekursiivinen.png)