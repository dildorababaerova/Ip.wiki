
ipconfig
ipconfig on Windows-käyttöjärjestelmän komentorivityökalu, joka näyttää tietoja tietokoneen
verkkoliitännöistä. Komento tulostaa tietoja verkkoliitännöistä, kuten IP-osoitteista, aliverkoista,
oletusyhdyskäytävästä ja DNS-palvelimista.
Nähdäksesi tietoja verkkoliitännöistä, avaa komentorivi ja kirjoita seuraava komento:
ipconfig /all
ping
ping on verkko-osoitteen saavutettavuuden testaamiseen käytettävä komentorivityökalu. Komento lähettää
ICMP-paketteja määritettyyn osoitteeseen ja odottaa vastausta. Ping-komento voi auttaa sinua selvittämään,
onko verkkoyhteys toimiva ja kuinka nopeasti tietoja siirretään.
ping-komento suoritetaan seuraavasti:
ping google.com
Tulos google.com:lle näyttää jotakuinkin tältä:
PS C:\Users\LeppalehtoEero> ping google.com
Pinging google.com [216.58.211.238] with 32 bytes of data:
Reply from 216.58.211.238: bytes=32 time=4ms TTL=59
Reply from 216.58.211.238: bytes=32 time=4ms TTL=59
Reply from 216.58.211.238: bytes=32 time=4ms TTL=59
Reply from 216.58.211.238: bytes=32 time=4ms TTL=59
Ping statistics for 216.58.211.238:
 Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
 Minimum = 4ms, Maximum = 4ms, Average = 4ms
nslookup
nslookup on verkko-osoitteiden ja IP-osoitteiden tietojen etsimiseen käytettävä komentorivityökalu. Komento
hakee DNS-tietoja määritetystä osoitteesta ja näyttää vastauksen, kuten IP-osoitteen ja verkkotunnukset.
Voit käyttää nslookup-komentoa seuraavasti:

nslookup yle.fi

Esimerkkitulos:
Server: DC1.starasoft.intra
Address: 10.66.0.2
Non-authoritative answer:
Name: yle.fi
Addresses: 2600:9000:2368:d000:1c:3b99:c0c0:93a1
 2600:9000:2368:f600:1c:3b99:c0c0:93a1
 2600:9000:2368:2a00:1c:3b99:c0c0:93a1
 2600:9000:2368:1000:1c:3b99:c0c0:93a1
 2600:9000:2368:d400:1c:3b99:c0c0:93a1
 2600:9000:2368:e600:1c:3b99:c0c0:93a1
 2600:9000:2368:f200:1c:3b99:c0c0:93a1
 2600:9000:2368:5000:1c:3b99:c0c0:93a1
 108.156.22.30
 108.156.22.60
 108.156.22.91
 108.156.22.49
Pääset interaktiiviseen nslookup-tilaan kirjoittamalla vain nslookup. Jos kirjoitat set type=ns, voit hakea
verkkotunnuksen nimenpalvelimet.
PS C:\Users\LeppalehtoEero> nslookup
Default Server: DC1.starasoft.intra
Address: 10.66.0.2
> set type=ns
> yle.fi
Server: DC1.starasoft.intra
Address: 10.66.0.2
Non-authoritative answer:
yle.fi nameserver = ns-76.awsdns-09.com
yle.fi nameserver = ns-1394.awsdns-46.org
yle.fi nameserver = ns-1882.awsdns-43.co.uk
yle.fi nameserver = ns-997.awsdns-60.net
ns-76.awsdns-09.com internet address = 205.251.192.76
ns-76.awsdns-09.com AAAA IPv6 address = 2600:9000:5300:4c00::1
ns-1394.awsdns-46.org internet address = 205.251.197.114
ns-1394.awsdns-46.org AAAA IPv6 address = 2600:9000:5305:7200::1
ns-1882.awsdns-43.co.uk internet address = 205.251.199.90
ns-1882.awsdns-43.co.uk AAAA IPv6 address = 2600:9000:5307:5a00::1
ns-997.awsdns-60.net internet address = 205.251.195.229
ns-997.awsdns-60.net AAAA IPv6 address = 2600:9000:5303:e500::1
> dev.jahtirekisteri.fi
Server: DC1.starasoft.intra
Address: 10.66.0.2
jahtirekisteri.fi
 primary name server = ns1.digitalocean.com
 responsible mail addr = hostmaster.jahtirekisteri.fi
 serial = 1704982361
 refresh = 10800 (3 hours)
 retry = 3600 (1 hour)
 expire = 604800 (7 days)
 default TTL = 1800 (30 mins)
>
netstat
netstat on verkko-osoitteiden ja porttien tilan tarkistamiseen käytettävä komentorivityökalu. Komento näyttää
aktiiviset verkkoyhteydet, porttien kuuntelutilan ja muut verkkoliikenteeseen liittyvät tiedot.
Voit käyttää netstat-komentoa seuraavasti:
netstat -ano
-a-valitsin näyttää kaikki yhteydet ja portit, -n-valitsin näyttää numeromuotoiset IP-osoitteet ja portit, ja -ovalitsin näyttää prosessin ID:t, jotka käyttävät yhteyksiä.
Pala tulosteesta:
 Proto Local Address Foreign Address State
 TCP 127.0.0.1:56757 ek3-a253-12:57095 ESTABLISHED
 TCP 127.0.0.1:56757 ek3-a253-12:57096 ESTABLISHED
 TCP 127.0.0.1:57095 ek3-a253-12:56757 ESTABLISHED
 TCP 127.0.0.1:57096 ek3-a253-12:56757 ESTABLISHED
 TCP 192.168.253.62:7680 ek3-a231-14:62052 TIME_WAIT
 TCP 192.168.253.62:7680 ek3-a231-19:62810 TIME_WAIT
 TCP 192.168.253.62:7680 DESKTOP-NF62LJN:52136 ESTABLISHED
 TCP 192.168.253.62:7680 ek3-a253-09:52464 TIME_WAIT
 TCP 192.168.253.62:7680 ek3-a253-09:52465 TIME_WAIT
 TCP 192.168.253.62:7680 ek3-a253-09:52467 TIME_WAIT
 TCP 192.168.253.62:7680 ek3-a253-09:52470 TIME_WAIT
 TCP 192.168.253.62:55441 stara-sccm:http ESTABLISHED
 TCP 192.168.253.62:55855 52.112.238.120:https ESTABLISHED
 TCP 192.168.253.62:56695 lq-in-f188:5228 ESTABLISHED
 TCP 192.168.253.62:57365 20.199.120.85:https ESTABLISHED
 TCP 192.168.253.62:57961 52.112.238.125:https ESTABLISHED
 TCP 192.168.253.62:57985 QNAP-3:microsoft-ds ESTABLISHED
 TCP 192.168.253.62:58141 20.199.120.151:https ESTABLISHED
 TCP 192.168.253.62:58170 lb-140-82-114-22-iad:https ESTABLISHED
 TCP 192.168.253.62:58240 a2-21-96-88:https CLOSE_WAIT
 TCP 192.168.253.62:58250 13.107.213.67:https CLOSE_WAIT
...
arp
arp on verkko-osoitteiden ja MAC-osoitteiden välisten yhteyksien tarkistamiseen käytettävä
komentorivityökalu. Komento näyttää ARP-taulun, joka sisältää tietoja verkkoliitännöistä ja niiden MACosoitteista.
Voit käyttää arp-komentoa seuraavasti:
arp -a
-a-valitsin näyttää ARP-taulun.
Tulos näyttää jotakuinkin tältä:
PS C:\Users\LeppalehtoEero> arp -a
Interface: 192.168.40.1 --- 0x9
 Internet Address Physical Address Type
 192.168.40.255 ff-ff-ff-ff-ff-ff static
 224.0.0.0 01-00-5e-00-00-00 static
 224.0.0.22 01-00-5e-00-00-16 static
 224.0.0.251 01-00-5e-00-00-fb static
 224.0.0.252 01-00-5e-00-00-fc static
 239.255.255.250 01-00-5e-7f-ff-fa static
Interface: 192.168.253.62 --- 0x11
 Internet Address Physical Address Type
 192.168.253.1 c8-cb-b8-de-6b-00 dynamic
 192.168.253.50 54-05-db-f2-df-fd dynamic
 192.168.253.58 54-05-db-f1-56-4e dynamic
 192.168.253.59 54-05-db-f1-57-fd dynamic
 192.168.253.63 54-05-db-f2-e0-78 dynamic
 192.168.253.70 54-05-db-f2-da-e4 dynamic
 192.168.253.201 1a-2b-3c-4d-61-8e dynamic
 192.168.253.225 1a-2b-3c-4d-62-22 dynamic
 192.168.253.255 ff-ff-ff-ff-ff-ff static
 224.0.0.0 01-00-5e-00-00-00 static
 224.0.0.22 01-00-5e-00-00-16 static
 224.0.0.251 01-00-5e-00-00-fb static
 224.0.0.252 01-00-5e-00-00-fc static
 239.255.255.250 01-00-5e-7f-ff-fa static
 255.255.255.255 ff-ff-ff-ff-ff-ff static
Interface: 192.168.196.1 --- 0x12

 Internet Address Physical Address Type
 192.168.196.255 ff-ff-ff-ff-ff-ff static
 224.0.0.0 01-00-5e-00-00-00 static
 224.0.0.22 01-00-5e-00-00-16 static
 224.0.0.251 01-00-5e-00-00-fb static
 224.0.0.252 01-00-5e-00-00-fc static
 239.255.255.250 01-00-5e-7f-ff-fa static
Type -sarake kertoo, onko MAC-osoite dynamic vai static. Dynamic tarkoittaa, että MAC-osoite on saatu
verkon kautta broadcastilla, kun taas static tarkoittaa, että MAC-osoite on määritetty manuaalisesti. Dynamicosoitteet tyhjenevät ajan myötä, kun taas static-osoitteet pysyvät samoina.
arpwatch on verkko-osoitteiden ja MAC-osoitteiden seurantaan käytettävä työkalu. Se tallentaa
verkkoliikenteen tietoja ja hälyttää, jos havaitsee epäilyttävää toimintaa.
tracert
tracert on reititystietojen tarkistamiseen käytettävä komentorivityökalu. Komento näyttää reitin, jonka
tietopaketti kulkee määritetystä lähteestä määränpäähän. Tracert auttaa sinua selvittämään, mitkä reitit
tietopaketti kulkee ja kuinka nopeasti se saavuttaa määränpään.
Verrattuna ping-komentoon, tracert näyttää reitin, jota tietopaketti kulkee, kun taas ping vain testaa
yhteyden määränpäähän. tracert-komennolla voit selvittää, missä reitillä on ongelmia ja mikä aiheuttaa
viiveitä.
Voit käyttää tracert-komentoa seuraavasti:
tracert google.com
Tracing route to google.com [216.58.211.238]
over a maximum of 30 hops:
 1 <1 ms <1 ms <1 ms 192.168.253.1
 2 <1 ms <1 ms <1 ms 192.168.66.1
 3 1 ms 1 ms 1 ms 62-183-143-129.co.dnainternet.fi [62.183.143.129]
 4 1 ms 1 ms 2 ms rai1-sr21.net.dnaip.fi [62.78.100.209]
 5 4 ms 4 ms 4 ms 142.250.169.179
 6 5 ms 5 ms 4 ms 142.250.169.178
 7 5 ms 5 ms 4 ms 142.251.52.197
 8 4 ms 4 ms 4 ms 142.251.235.111
 9 4 ms 4 ms 4 ms mad07s20-in-f14.1e100.net [216.58.211.238]
Trace complete.
Toinen tulos dev.jahtirekisteri.fi:lle:
PS C:\Users\LeppalehtoEero> tracert dev.jahtirekisteri.fi

Tracing route to dev.jahtirekisteri.fi [164.92.130.62]
over a maximum of 30 hops:
 1 <1 ms <1 ms <1 ms 192.168.253.1
 2 <1 ms <1 ms <1 ms 192.168.66.1
 3 5 ms 2 ms 2 ms 62-183-143-129.co.dnainternet.fi [62.183.143.129]
 4 1 ms 1 ms 1 ms rai1-sr21.net.dnaip.fi [62.78.100.209]
 5 16 ms 13 ms 24 ms 148.122.9.30
 6 6 ms 5 ms 5 ms ti3002b400-ae100-0.ti.telenor.net [148.122.9.29]
 7 42 ms 42 ms 42 ms ti3001c360-ae8-0.ti.telenor.net [146.172.105.78]
 8 36 ms 36 ms 36 ms ti3004c400-ae15-0.ti.telenor.net [146.172.14.122]
 9 46 ms 41 ms 41 ms ti9002b400-ae4-0.ti.telenor.net [146.172.105.74]
10 36 ms 37 ms 36 ms 195.66.226.25
11 * * * Request timed out.
12 * * * Request timed out.
13 * * * Request timed out.
14 * * * Request timed out.
15 * * * Request timed out.
16 58 ms 57 ms 56 ms 164.92.130.62
Trace complete.
Jos saat Request timed out -viestin, se tarkoittaa, että reititysreitillä on ongelmia tai palomuuri estää ICMPpakettien läpimenon, mutta se silti voi lähettää tietopaketteja seuraaville reitittimille. Jos "round-trip time"
vaihtelee suuresti, se voi viitata verkkoliikenteen ruuhkautumiseen tai ongelmiin reitityksessä.
Mikäli 30 reititysaskelta ei riitä, voit käyttää -h-valitsinta määrittääksesi maksimimäärän reititysaskeleita.
Esimerkiksi:
tracert -h 50 google.com
route
route on reititystaulujen tarkistamiseen ja hallintaan käytettävä komentorivityökalu. Komento näyttää
reititystaulut, jotka määrittävät, miten tietopaketit ohjataan verkon läpi määränpäähän.
Voit käyttää route-komentoa seuraavasti:
route PRINT -4
PRINT-valitsin näyttää reititystaulut, ja -4-valitsin näyttää vain IPv4-taulut.
Tulos näyttää jotakuinkin tältä:
PS C:\Users\LeppalehtoEero> route PRINT -4
===========================================================================
Interface List


17...54 05 db f2 da e8 ......Intel(R) Ethernet Connection (7) I219-V
 9...00 50 56 c0 00 01 ......VMware Virtual Ethernet Adapter for VMnet1
18...00 50 56 c0 00 08 ......VMware Virtual Ethernet Adapter for VMnet8
14...40 1c 83 42 9e 87 ......Bluetooth Device (Personal Area Network)
 1...........................Software Loopback Interface 1
21...00 15 5d 44 54 f6 ......Hyper-V Virtual Ethernet Adapter
===========================================================================
IPv4 Route Table
===========================================================================
Active Routes:
Network Destination Netmask Gateway Interface Metric
 0.0.0.0 0.0.0.0 192.168.253.1 192.168.253.62 25
 127.0.0.0 255.0.0.0 On-link 127.0.0.1 331
 127.0.0.1 255.255.255.255 On-link 127.0.0.1 331
 127.255.255.255 255.255.255.255 On-link 127.0.0.1 331
 172.27.112.0 255.255.240.0 On-link 172.27.112.1 5256
 172.27.112.1 255.255.255.255 On-link 172.27.112.1 5256
 172.27.127.255 255.255.255.255 On-link 172.27.112.1 5256
 192.168.40.0 255.255.255.0 On-link 192.168.40.1 291
 192.168.40.1 255.255.255.255 On-link 192.168.40.1 291
 192.168.40.255 255.255.255.255 On-link 192.168.40.1 291
 192.168.196.0 255.255.255.0 On-link 192.168.196.1 291
 192.168.196.1 255.255.255.255 On-link 192.168.196.1 291
 192.168.196.255 255.255.255.255 On-link 192.168.196.1 291
 192.168.253.0 255.255.255.0 On-link 192.168.253.62 281
 192.168.253.62 255.255.255.255 On-link 192.168.253.62 281
 192.168.253.255 255.255.255.255 On-link 192.168.253.62 281
 224.0.0.0 240.0.0.0 On-link 127.0.0.1 331
 224.0.0.0 240.0.0.0 On-link 192.168.253.62 281
 224.0.0.0 240.0.0.0 On-link 172.27.112.1 5256
 224.0.0.0 240.0.0.0 On-link 192.168.40.1 291
 224.0.0.0 240.0.0.0 On-link 192.168.196.1 291
 255.255.255.255 255.255.255.255 On-link 127.0.0.1 331
 255.255.255.255 255.255.255.255 On-link 192.168.253.62 281
 255.255.255.255 255.255.255.255 On-link 172.27.112.1 5256
 255.255.255.255 255.255.255.255 On-link 192.168.40.1 291
 255.255.255.255 255.255.255.255 On-link 192.168.196.1 291
===========================================================================
Persistent Routes:
 None
Tässä taulussa Network Destination on verkko-osoite, Netmask on aliverkon peite, Gateway on reititin,
Interface on verkkoliitäntä, ja Metric on reititysmetriikka, joka määrittää, mitä reittiä käytetään ensisijaisesti.
On-link tarkoittaa, että verkko-osoite on suoraan kytketty verkkoliitäntään, kun taas reitittimen kohdalla se
tarkoittaa, että tietopaketit ohjataan reitittimen kautta.
muuta
--help tai -h-valitsin antaa lisätietoja komentojen käytöstä ja valitsimista. Esimerkiksi:

ipconfig --help
ping -h
nslookup -h