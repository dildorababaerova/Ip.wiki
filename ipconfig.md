## ipconfig on Windows-käyttöjärjestelmän komentorivityökalu, joka näyttää tietoja tietokoneen
verkkoliitännöistä. Komento tulostaa tietoja verkkoliitännöistä, kuten IP-osoitteista, aliverkoista,
oletusyhdyskäytävästä ja DNS-palvelimista.
Nähdäksesi tietoja verkkoliitännöistä, avaa komentorivi ja kirjoita seuraava komento:
`ipconfig /all`
## ping
ping on verkko-osoitteen saavutettavuuden testaamiseen käytettävä komentorivityökalu. Komento lähettää
ICMP-paketteja määritettyyn osoitteeseen ja odottaa vastausta. Ping-komento voi auttaa sinua selvittämään,
onko verkkoyhteys toimiva ja kuinka nopeasti tietoja siirretään.
ping-komento suoritetaan seuraavasti:
`ping google.com`
Tulos google.com:lle näyttää jotakuinkin tältä:
`PS C:\Users\LeppalehtoEero> ping google.com
Pinging google.com [216.58.211.238] with 32 bytes of data:
Reply from 216.58.211.238: bytes=32 time=4ms TTL=59
Reply from 216.58.211.238: bytes=32 time=4ms TTL=59
Reply from 216.58.211.238: bytes=32 time=4ms TTL=59
Reply from 216.58.211.238: bytes=32 time=4ms TTL=59
Ping statistics for 216.58.211.238:
 Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
 Minimum = 4ms, Maximum = 4ms, Average = 4ms`




