# Linux-tiedostojärjestelmän työkuormaprofilointi

Mittauspäivä 2.12.2026. Tutkimuksen tarkoitus on selvittää, minkä kokoisten
tiedostojen ja I/O-siirtojen optimointi hyödyttäisi NVMe-pohjaista
LBA/OID-tallennusta. Linuxin työkuorma toimii empiirisenä lähtöaineistona
uuden hierarkkisen OID=LBA-tiedostojärjestelmän suunnittelulle. Arkkitehtuuripäätökset edellyttävät edustavia
pitkäaikaisia mittauksia.

Aiemmissa neljässä staattisessa skannauksessa 55–66 % tiedostoista oli
enintään 4 KiB ja 85–88 % enintään 16 KiB. Suuret tiedostot kuluttivat
suurimman osan tilasta. Nämä lähtötiedot eivät vielä kerro käyttöaktiivisuutta.

## Toteutus

Itsenäinen fsprof-työkalu toteutettiin paikalliseen
/home/lapere/Src/fs/fsprof-hakemistoon. Tämä raportti julkaisee toteutuksen
tilanteen ja testihavainnot. Työkalun lähdekoodi ja raaka-aineisto ovat
toistaiseksi kyseisessä paikallisessa hakemistossa.

Python ja BCC lataavat erilliset eBPF-ohjelmat. Perustila yhdistää
vfs_read/vfs_write-sisääntulon ja paluun, lukee inoden loogisen koon
sisääntulossa ja aggregoi määrät, onnistumiset, virheet, pyydetyt ja
toteutuneet tavut sekä monotoniset latenssit kernelissä. Read/pread ja
write/pwrite yhdistyvät omiksi luku- ja kirjoitusluokikseen.

Tarkka tila lisää avaukset, sulkemiset, statin, fsync/fdatasync-yhteisluokan,
hakemiston lukemisen, unlinkin, renamen, truncaten, fallocaten, vektorisiirrot
ja osan luomisista. Kokoluokkia on 18 ja rajat vastaavat file_sizes.py:tä.
Create-kutsuista ei päätellä lapsen tiedostokokoa.

Mukana ovat tiedostokoon ja toteutuneen siirtokoon kaksiulotteiset
histogrammit, sparse candidate -laskurit sekä rajatut append-, ylikirjoitus-
ja kokoluokan ylityshavainnot. Lohkolaitteiden lähetysyritykset kerätään
block_rq_issue-tracepointista. Linuxin diskstats antaa valmistuneet määrät,
tavut ja yhteenlasketut ajat. Jonosyvyys näytteistetään määräajoin.

PID-, UID-, laite-, tiedostojärjestelmän magic- ja cgroup-rajaukset ovat
käytettävissä. Mount-rajaus käyttää BTF:n mount-rakennetta ja fdinfo:n
mount-ID:tä. Sen yhteydessä unlink, rename ja create jäävät pois, koska
valitut koettimet eivät yksilöi mountia.

Keräin ei lue tiedostosisältöä, tallenna tiedostonimiä tai lähetä
mittausaineistoa verkkoon. BPF-taulut ovat rajattuja. CSV ja JSONL sisältävät
kumulatiivisia aikaleimattuja näytteitä. SIGINT/SIGTERM tallentavat
loppunäytteen. HTML-raportti toimii ilman root-oikeuksia tai verkkoyhteyttä.

## KUHAssa suoritetut testit

Ympäristö oli natiivi Debian Linux, kernel 6.12.111+deb13-amd64,
ext4 ja NVMe-laite. BCC:n koettimet ladattiin onnistuneesti.

| Testi | Odotettu | Havaittu |
|---|---:|---:|
| Skalaariluvut, yhdeksän kokoa ja kolme kierrosta | 27 | 27 |
| Skalaarikirjoitukset, sama kohortti | 27 | 27 |
| Rinnakkaiset kirjoitukset kahdesta prosessista | 1000 | 1000 |
| Tarkoitukselliset EFAULT-lukuvirheet | 2 | 2 |
| Mount-rajauksen sisäiset siirrot | 54 | 54 |
| Toisen ext4-mountin kontrollisiirrot rajatussa aineistossa | 0 | 0 |
| O_DIRECT-preadv | 1 | 1 |
| O_DIRECT-pwritev | 1 | 1 |

Testikoot olivat 0, 128, 512, 1024, 4096 ja 16384 tavua, 1 ja 16 MiB sekä
yli 1 GiB:n sparse-tiedosto. Pyydetyt ja toteutuneet tavut sekä
latenssihistogrammien havaintomäärät täsmäsivät. Lyhyt luku tiedoston lopussa
sisältyi vertailuun.

Metadatatestin avaus, sulkeminen, stat, kaksi synkronointia, truncate,
rename, unlink sekä skalaari- ja vektorisiirrot täsmäsivät. Alkuperäiset
filp_close- ja vfs_getattr-koettimet ohittivat osan poluista. Vaihto
filp_flush- ja vfs_getattr_nosec-koettimiin korjasi testatut tapaukset.

Mmap-sivun luku ja muutos tuottivat nolla havaintoa kaikilla neljällä
VFS-siirtokoettimella. Tämä osoittaa aineiston kattavuusrajan.
Erillinen kohorttitesti varmisti 90 lukua ja 90 kirjoitusta sekä SIGTERM-
lopetuksen CSV-tallennuksen. Samalle tiedostojoukolle muodostettiin
staattinen CSV ja HTML-vertailuraportti.

## Mitattu overhead

Kolme kierrosta, vaihtuva ajojärjestys ja uusi prosessi kullekin ajolle.
Kuorma teki 50 000 paria 4096 tavun pwrite/pread-kutsuja samalla sivulla.
Käännös ja näytteiden kirjoitus olivat ajoitetun osuuden ulkopuolella.

| Tila | Mediaaniaika | Muutos |
|---|---:|---:|
| Ilman mittausta | 0,183 s | — |
| Perustila | 0,248 s | +35,5 % |
| Tarkka tila | 0,260 s | +42,1 % |

Alle 2 % tavoite jäi tässä mikrobenchmarkissa saavuttamatta. Kuorma korostaa
koettimien kiinteää kustannusta hyvin nopeassa välimuisti-I/O:ssa.
Normaalikuorman hidastuminen ja tuotantolokien kasvunopeus ovat mittaamatta.
BPF-karttojen fdinfo-memlock oli perustilassa noin 4,68 MB ja tarkassa tilassa
6,62 MB. Keräimen RSS-huippu oli noin 195–205 MiB ja sisältää BCC-käännöksen.

## Raportointi ja laskennallinen malli

Raportti sisältää kokoluokkajakaumat, tavut, kestot, histogrammeista lasketut
P50/P95/P99-arvot, siirtokoon lämpökartat, lohkolähetyskoot ja
näytteistetyn jonosyvyyden. Latenssilokerot ovat kaksikantaisia
nanosekuntivälejä ja prosenttipiste esitetään lokeron ylärajana.
Yhteenlaskettu operaatiokesto sisältää odotusta ja rinnakkaisuutta.

file_sizes.py:n CSV voidaan yhdistää käyttäjän vahvistamalle samalle
tiedostojoukolle. Raportti laskee aktiivisuusindeksin ja inline-mahtumisen
vaihteluvälit 512–16384 tavun lohkoille ja 64–512 tavun metadatalle.
Osittain inline-rajan ylittävä kokoluokka tuottaa ala- ja ylärajan.
Suorituskykyhyötyä ei ole vielä mitattu LBA/OID-prototyypillä.

## Keskeneräiset mittaukset ja rajoitteet

24–168 tunnin kestävyys ja HAUKIn WSL2-yhteensopivuus ovat testaamatta.
WSL2:ssa BTF, kernelin otsakkeet, symbolit ja tracefs on tarkistettava
erikseen. Vieraan lohkolaite voi olla virtuaalinen.

Page cachen osumaprosentti, readahead, journalin liikenne, io_uring-kattavuus,
luotettava peräkkäisen ja satunnaisen käytön seuranta sekä tiedostojen
elinkaaret jäävät avoimiksi. Käytössä ovat vain koko koneen VM-laskurit.
VFS- ja lohkotavujen suhteesta ei lasketa välimuistin osumaprosenttia.

Lohkoliikenne koskee koko laitetta ja sisältää myös keräimen mahdollisen
levyliikenteen. Suoraa tiedostokohdistusta ei tehdä. Jonosyvyyden
määräaikaisnäyte voi ohittaa purskeet. Lähetyshistogrammi laskee myös
uudelleenlähetysyrityksiä. Linuxin tilastosektori on 512 tavua, laitteen
looginen lohkokoko tallennetaan erikseen.

Inodeen päätymättömät virheet ja koettimet ohittavat kernelipolut voivat
jäädä pois. BPF-map-virheet kirjataan, kretprobe-ohitusten määrä on
tuntematon. Samanaikaiset koonmuutokset ja viivästetty allokointi vaikuttavat
sparse- ja kasvuhavaintoihin.

Aineisto vahvistaa työkalun testatut laskurit. Tutkimuskysymys parhaasta
peruslohko- tai inline-koosta vaatii seuraavaksi edustavan pitkäaikaisen
työkuorman sekä mittauksen vaikutuksen arvioinnin kyseisessä kuormassa.

Linuxin mittausmekanismien tulkinnan lähteet ovat
[kernelin I/O-tilastot](https://docs.kernel.org/admin-guide/iostats.html)
ja [kprobe/kretprobe-ohje](https://docs.kernel.org/trace/kprobes.html).
