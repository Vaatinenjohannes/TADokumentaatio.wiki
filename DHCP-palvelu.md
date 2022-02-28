# Asetustenjakelu
Nykyisissä TCP/IP-verkoissa työasemat saavat asetuksensa DHCP-palvelimelta. 

![DHCP-liikenne](https://github.com/Vaatinenjohannes/TADokumentaatio/blob/main/docs/pictures/DHCPliikenne.png)

## Asetusten haku ensimmäisen kerran

**DHCP Discovery**-viesti lähetetään verkon kaikille koneille, koska DHCP-asiakkaan asetuksissa ei ole tietoa DHCP-palvelimen osoitteista (MAC- tai IP-osoite). Kaikkien koneiden MAC-osoite on `FF-FF-FF-FF-FF-FF` ja IP-osoitteena on 255.255.255.255. Tälläisesta sanomasta käytetään termiä yleislevitysviesti (broadcast). Niitä voi käyttää vain omassa lähiverkossa. Viestin tarkoituksena on saada vastaus DHCP-palvelimena toimivalta koneelta.

Palvelin vastaa