# Aplikacija za tehnički pregled vozila
## Općenito
1. Da li je dovoljno da uloga ove aplikacije bude samo zakazivanje pregleda od strane korisnika (aplikacija sadrži podatke o stanicama za pregled vozila i omogućuje korisniku zakazivanje pregleda)?  
2. Da li želite da aplikacija omogući registraciju stanice za tehnički pregled vozila a prethodno da nema nikakvih registrovanih stanica (aplikacija ne sadrži podatke o stanicama za pregled vozila)?*
## Registracija/Login korisnika
1. Da li želite da korisnik ima opciju samo registracije ličnih podataka a zatim da odabere vrstu pregleda i doda podatke o svom vozilu ili da se pri registraciji odmah zatraži unos podataka o vrsti pregleda vozila?
2. Da li je dovoljno da korisnik pri registraciji ima mogućnost unosa sljedećih podataka:
> * ime i prezime,
> * grad, 
> * broj telefona, 
> * marka/tip vozila, 
> * password
3. Da li je dovoljno da pri login-u korisnik unese samo ime i password?
4. Da li je dovoljno da nakon login-a korisnik ima izbor da zakaže i otkaže pregled?
## Unos podataka o vrsti pregleda
1. Da li je dovoljno da korisnik ima opciju izbora vrste pregleda:
> * Redovni tehnički pregled (obavljaju se jednom godišnje u periodu ne dužem od 30 dana prije isteka registracije)
> * Vanredni tehički pregled (nakon saobraćajne nezgode kad su na vozilu oštećeni sklopovi i uređaji koji su bitni za sigurnost saobraćaja ili kad je nastupila veća materijalna šteta, za vozilo postoje osnovi sumnje u tehničku neispravnost uređaja za upravljanje ili uređaja za zaustavljanje, vozila za koje se opravdano posumnja da ima neispravan uređaj za pogon na tečni plin itd.)
> * Preventivni tehnički pregled (obavlja se nakon proteka šest mjeseci od redovnog tehničkog pregleda, a podliježu mu rent a car vozila, vozila kojima se obavlja osposobljavanje kandidata za vozača, vozila kojima se obavlja taksi prijevoz, autobusi, teretna i priključna vozila za prijevoz opasnih materija)
2. Da li je dovoljno da se nakon odabira vrste pregleda korisniku ponudi odgovarajuća lista (u zavisnosti od vrste pregleda i grada kojeg je korisnik unio) za odabir željene stanice za pregled?
3. Da li želite da omogućite korisniku odabir datuma pregleda?
3. Da li je dovoljno da nakon odabira stanice za pregled korisnik dobije povratnu informaciju o tome da je pregled zakazan?

Ako je vaš odgovor na pitanje (*) da: 
## Registracija/login stanice za tehnički pregled
1. Da li je dovoljno da aplikacija na početnom prozoru ima opciju registruj stanicu?
2. Da li je dovoljno da se pri registraciji stanice samo doda naziv stanice, grad i broj telefona u kojem se ona nalazi?
3. Da li je dovoljno da se ovlaštenoj osobi (stanica) omogući login putem naziva stanice i passworda?
4. Da li je dovoljno da ovlaštena osoba ima listu zakazanih pregleda u stanici?
5. Da li želite da se ovlaštenoj osobi omogući popunjavanje izvještaja o pregledu vozila?
### Izvještaj o pregledu
1. Da li je dovoljno da ovlaštena osoba popuni sljedeće podatke:
> * kategorija vozila (teška/lahka)
> * registarski broj
> * marka/tip vozila
> * godina proizvodnje
> * rezultat pregleda (ocjena ispravnosti vozila)
> * datum vršenja pregleda
2. Da li želite da korisniku koji je zakazao pregled omogućite prikaz izvještaja?


## Odgovori

1. Ovu aplikaciju koristi uposlenik u firmi koja nudi tehnički pregled vozila. Ovoj aplikaciji ne mogu pristupiti klijenti firme / vlasnici vozila. Uz to je još potrebno da se može zapisati rezultat tehničkog pregleda vozila.
2. Nije potrebno poznavati da postoji druge stanice. Ova aplikacija treba da bude namijenjena za jednu stanicu. Ovo znači da treba aplikacija znati o mjestu te stanice za pregled i neke osnovne informacije kao što su ime firme i radno vrijeme. 

----------------------------------------------------------------------------------------------

1. Uposlenik unosi sve podatke. Podaci o vlasniku vozila. Podaci o autu. Podaci o pregledu i ishodu pregleda.
2. Uposlenik o osobi unosi ime, prezime, broj lične karte. O vozilu su potrebni sljedeći podaci: 
 - Marka i tip vozila, 
 - jačina motora u kW, 
 - tip goriva, 
 - kategorija vozila, 
 - broj vrata,
 - broj sjedišta, 
 - godište vozila,
 - boja vozila,
 - kubikaža motora 
 - broj motora,
 - broj šasije
 O pregledu je potrebno zabilježiti sljedeće podatke:
 - Da li je auto tehinčki ispravno i spremno za izlazak na cestu?
 - Da li zadovoljava ekološku kategoriju koja mu je dodijeljena?
3. Aplikaciji pristupaju zaposlenici i imat će samo jednu šifru koju samo oni znaju.
4. Zakazivanje i otkazivanje pregleda vrši zaposlenik i može otkazati pregled koji se još nije desio.
----------------------------------------------------------------------------------------------------

1. Jeste.
2. Ne.
3. Ovo sve unosi uposlenik.
4. Nema stanice.

-------------------------------------------------------------------------------------------

1. Ne postoji pojam stanice.
2. -
3. odgovoreno iznad.
4. Potrebno je.
5. Da.

-------------------------------------------------------------------------------------------

1. Odgovoreno iznad.
2. Da.