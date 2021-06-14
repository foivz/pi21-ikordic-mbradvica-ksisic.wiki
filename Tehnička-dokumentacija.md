
# 1. Opis i analiza problemske domene

Aplikacija FunctionBar je programska potpora za kafiće. Kao primarnu funkciju kafića možemo istaknuti posluživanje ljudi, izdavanje računa te upravljanje količinom robe. Korisnici ove aplikacije su vlasnici kafića te njihovi zaposlenici koji imaju mogućnost upravljanja artiklima, izdavanja računa, uvid u račune te mogućnost naručivanja robe, tj. kreiranja narudžbenice. Aplikacija podržava dvije korisničke uloge: administrator i korisnik. Administratoru su dostupne sve funkcionalnosti aplikacije, dok korisnička uloga _korisnik_ ima samo mogućnosti: prijava u sustav, izdavanje računa, upravljanje rezervacijama i inventura. Korisničkoj ulozi _administrator_ su dostupne sve funckcionalnosti te je ona namijenjena vlasnicima i voditeljima kafića/ugostiteljskih objekata.

Također možemo istaknuti i funkcionalnosti kao što su uvid u financijsko stanje i izrada financijskih obračuna. Glavni cilj ove aplikacije je olakšati rad kafićima, tako da su korisncima aplikacije sve nabrojane funcionalnosti na jednom mjestu.


# 2.Specifikacija zahtjeva

  
## 2.1 Uvod

Poglavlje „specifikacija zahtjeva&quot; obuhvaća i detaljno opisuje funkcionalne i nefunckionalne korisničke zahtjeve, kompatibilne operacijske sustave za pokretanje same aplikacije te potrebna predznanja za rukovanje aplikacijom FunctionBar.

    
### 2.1.1 Domena

Programsko rješenje sadrži aplikaciju _FunctionBar_ te bazu podataka _FunctionBarDataBase_, u kojoj su sadržani svi potrebni podaci za kvalitetno funkcioniranje aplikacije. Aplikacija _FunctionBar_ omogućuje:

- Prijavu i registraciju korisnika u sustav
- Upravljanje korisničkim računima zaposlenika
- Upravljanje i pregled rezervacija
- Pregled i upravljanje artiklima
- Kreiranje, izdavanje i storniranje računa
- Pregled statistike (izvješća)
- Naručivanje robe
- Zaprimanje robe
- Inventuru (kreiranje inventurne liste)

Važno je za napomenuti kako će isporuka proizvoda uključiti i podatke za prijavu u sustav (korisničke račune) te educiranje osoblja o pravilnom korištenju aplikacije.

    
### 2.1.2 Korisnici aplikacije

Postoje dvije korisničke uloge: _administrator_ i _korisnik_.

- Administrator – korisnička uloga koja ima najveće ovlasti. Namijenjena je vlasnicima kafića/voditeljima. Sadrži sve ovlasti kao i _korisnik_ te ih dodatno proširuje. Sve funkcionalnosti su dostupne ovoj korisničkoj ulozi.
- Korisnik – korisnička uloga namijenjena konobarima koja ima mogućnost prijave u sustav, izdavanja i kreiranja računa, pregled artikala, upravljanje rezervacijama te zaprimanje robe.

    
### 2.1.3 Perspektiva proizvoda

Kao što je već spomenuto, rad aplikacije je ovisan o bazi podataka koja sadrži nužne podatke za normalno funkcioniranje aplikacije. Drugim riječima, aplikacija i baza surađuju pri svakodnevnom radu, gdje akcije kranjeg korisnika rezultiraju ažuriranjem i promjenom stanja u bazi podataka. Aplikacija _FunctionBar_ je kompatibilna sa sljedećim operacijskim sustavima:

- Windows 7 SP1
- Windows 8
- Windows 8.1
- Windows 10
- Windows Server 2012

    
### 2.1.4 Funkcionalnosti programskog proizvoda

Oznaka | Naziv | Kratki opis | Odgovorni član tima
------ | ----- | ----------- | -------------------
F01    |Registracija i prijava | Registracija i prijava u sustav s dvije različite uloge,administrator i obican korisnik. Administrator ima veću razinu ovlasti te može obavljati funkcionalnosti poput upravljanja artiklima, zaposlenicima, storniranja računa itd.| Mirela Bradvica
F02 | Upravljanje artiklima | Upravljanje artiklima služi za CRUD operacije nad artiklima kojima kafić raspolaže | Mirela Bradvica
F03 | Upravljanje zaposlenicima | Upravljanje zaposlenicima služi za kreiranje i održavanje korisničkih računa s kojima se moguće prijaviti u sustav, kao i promjena postojećih uloga | Mirela Bradvica
F04 | Izdavanje i kreiranje računa | Izdavanje i kreiranje računa služi za kreiranje,izdavanje i potencijalno storniranje računa | Iva Kordić
F05 | Upravljanje rezervacijama| Mogućnost da se obavi rezervacija stola, što se evidentira u sustavu | Iva Kordić
F06 | Naručivanje robe | Funkcionalnost služi za naručivanje robe, odnosno za kreiranje narudžbenica | Iva Kordić
F07 | Zaprimanje robe | Funkcionalnost služi za evidentrianje zaprimljene robe | Klara Šišić
F08 | Inventura | Funkcionalnost za proveđenje inventure | Klara Šišić
F09 | Statistika | Služi za generiranje raznih izvještaja o poslovanju kafića u nekom vremenskom periodu | Klara Šišić

    
### 2.1.5 Potrebna predznanja

Korištenje aplikacije _FunctionBar_ zahtijeva osnovna poznavanja rada na računalu jer je aplikacija dizajnirana i osmišljena na način da bude što intuitivnija i jednostavnija za korištenje. Ukoliko korisniku u bilo koje vrijeme zatreba pomoć, implementirana je podrška, gdje je potrebno pritisnuti tipku „F1&quot; i prikazat će se sva potrebna pomoć i koraci koje treba poduzeti u dijaloškom okviru.

  
## 2.2 Detaljan opis funkcionalnosti

| Prijava i registracija u sustav | Funkcionalnost zadužena za prijavu i registraciju u sustav. Korisnik u formu unosi korisničko ime i lozinku. Korisničko ime se može sastojati isključivo od slova, a lozinka od kombinacije slova i brojeva. Ispravan unos podataka rezultira otvaranjem glavne početne forme. Nakon neuspješne prijave u sustav, ispisuje se poruka u neuspješnosti. Svaki korisnik ima svoj korisnički račun te je za registraciju istog potrebno unijeti podatke o korisniku, željeno korisničko ime i lozinku. |
| --- | --- |
| Upravljanje zaposlenicima | Služi za vođenje svih podataka o zaposlenima. Sve akcije obavlja korisnik. Moguće je unijeti novog zaposlenika, ažurirati postojećeg ili izbrisati. Svaki zaposlenik ima vlastiti korisnički račun. Svaka akcija korisnika rezultira promjenama u bazi i ostatku aplikacije. Dostupno administratoru. |
| Upravljanje rezervacijama | Služi za manipulaciju podataka o rezervacijama. Sve akcije obavlja korisnik. Potrebno je unijeti sve podatke koji se od njega traže kako bi akcija bila uspješna. Rezultira promjenama u bazi i ostatku aplikacije. Nakon obavljene operacije korisnik biva obaviješten o (ne)uspješnosti iste.Svaki stol u ugostiteljskom objektu ima broj kojim je reprezentiran u bazi i aplikaciji. Prilikom unosa rezervacije, potrebno je unijeti podatke o osobi koja ju je rezervirala, kao i označiti rezervirani stol. |
| Upravljanje artiklima | Služi za manipulaciju podataka o artiklima. Sve akcije obavlja korisnik. Pri unosu/ažuriranju artikla, potrebno je ispravno popuniti sve podatke u formi kako bi se promjene dogodile u bazi podataka. U protivnom se korisnika porukom obavještava o neispravnosti unosa. |
| Kreiranje i izdavanje računa | Služi za izdavanje i kreiranje računa. Sve akcije obavlja korisnik. Korisnik odabire artikle i njihovu količinu te nakon toga ispisuje račun. Važno je napomenuti kako korisnička uloga „Administrator&quot; ima mogućnost stornirati račun. |
| Naručivanje robe | Služi za manipulaciju i naručivanje robe. Korisnik odabire željenog dobavljača te artikle i količinu u kojoj su potrebni. Aplikacija automatski računa konačan iznos narudžbe na temelju cijene i količine naručenih artikala. Pritiskom na gumb „Naruči&quot;, sustav ispisuje poruku o (ne)uspješnoj narudžbi. Ukoliko je narudžba uspješna, kreirat će se narudžbenica. Dostupno administratoru. |
| Statistika | Služi za generiranje raznih izvještaja. Sve akcije obavlja korisnik. Korisnik odabire raspon datuma za koji želi izraditi izvještaj (npr. ukupan broj računa, broj zaposlenih, promet), nakon čega mu aplikacija generira detaljan izvještaj. Također, moguće je rezultate prikazati u obliku različitih grafova. Dostupno administratoru. |
| Zaprimanje robe | Služi za manipulaciju narudžbenicama. Korisnik prilikom zaprimanja robe odabire narudžbenicu koja sadrži zaprimljenu robu te može potvrditi uspješno zaprimanje. Nakon toga narudžbenica se ukloni s popisa aktivnih narudžbenica. |
| Inventura | Služi za kreiranje inventurne liste te ažuriranje količine artikla u sustavu. Moguće je odabrati željeni artikl, nakon čega će aplikacija ispisati količinu tog artikla na zalihi. Nakon upisa stvarne količine artikla u skladištu u polje, javlja se razlika stanja artikla sustava i skladišta (inventurni višak/manjak). Ako nema razlike, polje je zeleno, ako postoji razlika polje, je crveno. Klikom na gumb &quot;ažuriraj&quot; se ažurira količina artikla u sustavu na unesenu količinu na skladištu. |

    
### 2.2.1 Uvjeti izvođenja

Aplikaciju _FunctionBar_ može koristiti samo jedan korisnik istovremeno kako bi sve funkcionalnosti korektno radile. Također, količina informacija je ograničena, odnosno nije istovremeno moguće izdati račun i unijeti novog zaposlenika. Razlog tomu je očuvanje konzistentnosti performansi.

    
### 2.2.2 Zahtjevi baze podataka

Budući da se rad aplikacije oslanja i ovisi o bazi podataka, ona mora biti kvalitetno i arhitekturalno osmišljena i implementirana. To znači da treba biti minimalno u 3NF te dostupna u bilo kojem trenutku. Baza podataka za aplikaciju _FunctionBar_ sastoji se od 14 entiteta koji su dobiveni konceptualnom analizom poslovne domene i njezinih ograničenja. Među entitetima postoje 1:1, 1:N i M:N veze.

    
### 2.2.3 Nefunkcionalni zahtjevi

Prilikom izrade svake aplikacije, potrebno je obratiti pažnju i ispoštovati osnovne nefunkcionalne zahtjeve. Neki od njih, koji će biti realizirani u aplikaciji _FunctionBar_ su:

- **UX/UI** – korisničko sučelje treba biti intuitivno za korištenje, sve što se prikazuje treba biti čitko i jasno vidljivo, korisnik treba u svakom trenutku znati što će neki gumb/akcija napraviti, potrebno je obratiti pažnju na kontrast boja, izbjegavati preklapanje elemenata na ekranu i slično. Aplikacija podržava pomoć korisnicima u bilo kojem trenutku (pritisak na tipku F1).
- **Performanse** – aplikacija treba u što kraćem vremenskom intervalu „odraditi&quot; svoj posao, odnosno obraditi podatke
- **Sigurnost –** potrebno je dobro osigurati i zaštititi osjetljive podatke od trećih, zlonamjernih strana. U aplikaciji stoga postoji prijava u sustav za koju je potrebno unijeti ispravnu kombinaciju korisničkog imena i lozinke.
- **Dostupnost** – svaka funkcionalnost aplikacije treba biti dostupna u bilo kojem trenutku
- **Kvalitetna građa i arhitektura** – aplikacija treba znati raditi s pogreškama koje se eventualno mogu dogoditi u svakodnevnom poslovanju. Treba očekivati od korisnika da će negdje napraviti krivi unos te je stoga potrebno spriječiti „pad&quot; aplikacije i obavijestiti korisnika o neispravnom unosu/akciji.


# 3. Dizajn programskog rješenja
 Budući da je cijeli tim sudjelovao u izradi ERA modela te implementiranju istog u bazu podataka, ovdje će se prikazati čitav ERA model, a ne pojedinačno dio po dio za svakog člana tima. 

![](https://github.com/foivz/pi21-ikordic-mbradvica-ksisic/blob/master/ERA_FunctionBar.png)

![](https://github.com/foivz/pi21-ikordic-mbradvica-ksisic/blob/master/useCase.png)

  
## 3.1 Registracija i prijava, upravljanje artiklima, upravljanje zaposlenicima (Mirela Bradvica)

Ova cjelina obuhvaća sve funckionalnosti za koje je odgovorna Mirela Bradvica. Navedene funkcionalnosti rezultiraju sljedećim slučajevima korištenja:

![](https://github.com/foivz/pi21-ikordic-mbradvica-ksisic/blob/00b3970ab7719c5410338a77611493a77c01bc88/useCase_Mirela.png)

    
### 3.1.1 Slučaj korištenja „Prijava u sustav&quot;

Za korištenje aplikacije, potrebno se prijaviti u sustav pravilnim unosom korisničkog imena i lozinke. Prilikom pokretanja aplikacija, prvo se prikazuje forma za prijavu gdje je potrebno unijeti korisničko ime i lozinku. Ukoliko se unese ispravna kombinacija lozinke i korisničkog imena, otvara se glavna početna forma gdje su dostupne funkcionalnosti (ovisno s kojom ulogom se prijavi u sustav). Ukoliko se unese neispravna kombinacija lozinke i korisničkog imena, korisniku se ispisuje poruka o neuspješnosti prijave.

![](https://github.com/foivz/pi21-ikordic-mbradvica-ksisic/blob/c40338197e9adcb7664d6fcbaab316748a35c07b/aktivnost_prijava.vpd.png)
![](https://github.com/foivz/pi21-ikordic-mbradvica-ksisic/blob/master/mirela_sequence.png)
    
### 3.1.2 Slučaj korištenja „Upravljanje artiklima&quot;

Funkcionalnost „Upravljanje artiklima&quot; je djelomično dostupna ulozi korisniku, a djelomično administratoru. Stoga će biti podijeljena na dva slučaja korištenja. Uloga _korisnik_ ima samo mogućnost pregleda artikala, dok ju korisnička uloga _administrator_ proširuje na ažuriranje, dodavanje i brisanje artikala.

      
#### 3.1.2.1 Slučaj korištenja „Pregled artikala&quot;

Dakle, korisnička uloga _korisnik_ ima samo mogućnost pregleda artikala. U glavnoj formi, klikom na gumb **Artikli** , otvara se forma u kojoj su svi artikli grupirani prema svojoj vrsti. Npr. ukoliko se klikne na sokove, prikazat će se svi artikli koji su sokovi, ukoliko se klikne na alkoholna pića, prikazat će se sva alkoholna pića. Svaka vrsta artikla ima svoju sliku radi lakšeg snalaženja i traženja prilikom kreiranja računa

      
#### 3.1.2.2 Slučaj korištenja „Upravljanje artiklima (kompletan CRUD)&quot;

Korisničkoj ulozi _administrator_ bit će omogućena i prikazana tri dodatna gumba: **Unesi novi artikl, Ažuriraj artikl** i **Izbriši artikl.** Klikom na gumb **Unesi novi artikl,** otvorit će se nova forma gdje je potrebno ispravno unijeti sve podatke o novom artiklu, kliknuti na gumb **Spremi** , nakon čega će novi artikl biti unesen u bazu podataka. Klikom na gumb **Ažuriraj artikl,** otvorit će se forma koja prikazuje sve podatke o odabranom artiklu, a gdje je moguće ažurirati zapise o istom te ih spremiti. Klikom na gumb **Izbriši artikl** , odabrani artikl će biti izbrisan iz baze podataka. Također, prilikom svakog otvaranja nove forme, postojat će gumb **Odustani** , na čiji klik je moguće zatvoriti formu i vratiti se na početni zaslon.

    
### 3.1.3 Slučaj korištenja „Upravljanje zaposlenicima&quot;

Ova funkcionalnost je dostupna samo korisničkoj ulozi _administrator._ Na glavnoj formi, klikom na gumb **Upravljanje zaposlenima** , otvorit će se nova forma gdje su prikazani podaci o svim zaposlenicima. Klikom na gumb **Izbriši** , moguće je odabranog zaposlenika izbrisati iz baze podataka. Klikom na gumb **Detalji,** otvorit će se prozor sa svim detaljima o odabranom zaposleniku, gdje je moguće iste podatke ažurirati i spremiti. Klikom na gumb **Unesi novog zaposlenika** , otvorit će se forma s praznim poljima za unos novog zaposlenika.

![](https://github.com/foivz/pi21-ikordic-mbradvica-ksisic/blob/c40338197e9adcb7664d6fcbaab316748a35c07b/aktivnosti_crud_zaposlenici.vpd.png)
    
### 3.1.4 Dijagram klasa

![](https://github.com/foivz/pi21-ikordic-mbradvica-ksisic/blob/c40338197e9adcb7664d6fcbaab316748a35c07b/UML_mirela.vpd.png)

  
## 3.2 Izdavanje i kreiranje računa, Upravljanje rezervacijama, Naručivanje robe (Iva Kordić)

Ova cjelina obuhvaća sve funckionalnosti za koje je odgovorna Iva Kordić. Navedene funkcionalnosti rezultiraju sljedećim slučajevima korištenja:

![](https://github.com/foivz/pi21-ikordic-mbradvica-ksisic/blob/00b3970ab7719c5410338a77611493a77c01bc88/useCase_Iva.png)

    
### 3.2.1 Slučaj korištenja „Izdavanje i kreiranje računa&quot;

Nakon što se odaberu željeni artikli i njihova količina, klikom na gumb **Kreiraj račun** , kreira se novi račun s navedenim artiklima, njihovim količinama te ukupnim iznosom. Nakon kreiranja računa, artikli se umanjuju na skladištu za količinu koja se nalazi na računu. Također, moguće je vidjeti popis izdanih računa klikom na gumb **Računi** na početnoj formi.

![](https://github.com/foivz/pi21-ikordic-mbradvica-ksisic/blob/c40338197e9adcb7664d6fcbaab316748a35c07b/aktivnost_racuni.vpd.png)

    
### 3.2.2 Slučaj korištenja „Storniranje računa&quot;

Ukoliko je neki račun pogrešno kreiran, odnosno pogreškom su se krivi artikli ili njihove količine unijele, korisnička uloga _administrator_ ima mogućnost storno računa, gdje se taj račun briše iz dnevnog prometa i aktivnih računa. Svi artikli koji su se nalazili na tom računu, automatski se vraćaju na skladište u onoj količini u kojoj su se nalazili na računu.

    
### 3.2.3 Slučaj korištenja „Upravljanje rezervacijama&quot;

Klikom na gumb **Upravljanje rezervacijama** na početnoj formi, otvorit će se nova forma gdje se ispisuju sve aktivne rezervacije i broj stola za koji se odnose, kao i podaci o osobi koja je rezervirala stol. Svaka rezervacija se klikom na gumb **Izbriši,** uklanja iz sustava. Klikom na gumb **Unesi rezervaciju,** moguće je unijeti novu rezervaciju, ali samo za one stolove koju su slobodni (aplikacija će ih prikazati).
![](https://github.com/foivz/pi21-ikordic-mbradvica-ksisic/blob/c40338197e9adcb7664d6fcbaab316748a35c07b/aktivnosti_rezervacije.png)

![](https://github.com/foivz/pi21-ikordic-mbradvica-ksisic/blob/master/iva_sequence.vpd.png)
    
### 3.2.4 Slučaj korištenja „Naručivanje robe&quot;

Ova funkcionalnost je dostupna samo korisničkoj ulozi _administrator_. Na početnoj formi, klikom na gumb **Naručivanje robe** , otvara se forma u kojoj je moguće odabrati dobavljača, željeni artikl i njegovu količinu. Klikom na gumb **Naruči** , kreira se nova narudžbenica s unesenim artiklima i količinama te sustav automatski izračuna konačnu cijenu narudžbenice. Moguće je i odustati od narudžbe, klikom na gumb **Odustani** , nakon čega će se forma za kreiranje narudžbenice zatvoriti.

### 3.2.5 Dijagram klasa
![](https://github.com/foivz/pi21-ikordic-mbradvica-ksisic/blob/c40338197e9adcb7664d6fcbaab316748a35c07b/uml_iva.vpd.png)

  
## 3.3 Zaprimanje robe, Kreiranje inventurne liste, Statistika (Klara Šišić)

Ova cjelina obuhvaća sve funckionalnosti za koje je odgovorna Klara Šišić. Navedene funkcionalnosti rezultiraju sljedećim slučajevima korištenja:

![](https://github.com/foivz/pi21-ikordic-mbradvica-ksisic/blob/00b3970ab7719c5410338a77611493a77c01bc88/useCase_Klara.png)

    
### 3.3.1 Slučaj korištenja „Zaprimanje robe&quot;

Funkcionalnost zaprimanje robe je dostupna korisničkoj ulozi _administrator_. Klikom na gumb **Narudžbenice** , moguće je dobiti uvid u sve kreirane narudžbenice u sustavu. Prilikom zaprimanja robe, uspoređuje se poklapanje pristigle robe s artiklima i količinama u narudžbenici. Ukoliko se pristigla i naručena roba poklapa, moguće je klikom na gumb **Zaprimi** maknuti narudžbenicu s popisa, što zapravo označava uspješno zaprimanje robe.

![](https://github.com/foivz/pi21-ikordic-mbradvica-ksisic/blob/c40338197e9adcb7664d6fcbaab316748a35c07b/aktivnosti_zaprimanjeRobe.png)
![](https://github.com/foivz/pi21-ikordic-mbradvica-ksisic/blob/master/klara_sequence.png)
    
### 3.3.2 Slučaj korištenja „Brisanje narudžbenice&quot;

Klikom na gumb **Izbriši** u formi Narudžbenice, moguće je izbrisati željenu narudžbenicu čime se automatski brišu sve njezine stavke iz baze.

    
### 3.3.3 Slučaj korištenja „Kreiranje inventurne liste&quot;

Funkcionalnost kreiranje inventurne liste je dostupna svim korisničkim ulogama. Klikom na gumb **Inventura** , otvara se nova forma gdje je moguće dodati artikle iz skočnog izbornika za koje se želi provesti inventura. Odabirom željenog artikla, pored njega se ispisuje trenutna količina tog artikla u sustavu. Nakon utvrđivanja stvarne količine tog artikla, upisuje se stvarno stanje u polje, nakon čega aplikacija automatski izračuna razliku između količine u sustavu i stvarne količine.

![](https://github.com/foivz/pi21-ikordic-mbradvica-ksisic/blob/master/aktivnosti_inventura.png)
    
### 3.3.4 Slučaj korištenja „Ažuriranje stanja na skladištu&quot;

Nakon provođenja inventure, klikom na gumb **Ažuriraj stanje** u formi Inventura, sustav usklađuje i zapisuje rezultat inventure. Drugim riječima, količina nekog artikla se može povećati, smanjiti ili ostati ista, ovisno o tome je li došlo do inventurnog manjka/viška.

    
### 3.3.5 Slučaj korištenja „Statistika&quot;

Funkcionalnost Statistika je dostupna samo korisničkoj ulozi _administrator_. Na početnoj formi, klikom na gumb **Statistika** , otvorit će se nova forma sa izvještajima poslovanja u nekom periodu vremena, a koji pružaju potporu pri vođenju poslovanja kafića/ugostiteljskog objekta.

### 3.3.6 Dijagram klasa
Klase i odgovornosti za koje sam ja zadužena su označene zelenom bojom. Budući da se one nadovezuju na već prije izrađene klase od kolegica, stavljene su kao kontekst zbog jasnoće.
![](https://github.com/foivz/pi21-ikordic-mbradvica-ksisic/blob/c40338197e9adcb7664d6fcbaab316748a35c07b/UML_klara.png)


## Specifikacija projekta
Oznaka | Naziv | Kratki opis | Odgovorni član tima
------ | ----- | ----------- | -------------------
F01    |Registracija i prijava | Registracija i prijava u sustav s dvije različite uloge,administrator i obican korisnik. Administrator ima veću razinu ovlasti te može obavljati funkcionalnosti poput upravljanja artiklima, zaposlenicima, storniranja računa itd.| Mirela Bradvica
F02 | Upravljanje artiklima | Upravljanje artiklima služi za CRUD operacije nad artiklima kojima kafić raspolaže | Mirela Bradvica
F03 | Upravljanje zaposlenicima | Upravljanje zaposlenicima služi za kreiranje i održavanje korisničkih računa s kojima se moguće prijaviti u sustav, kao i promjena postojećih uloga | Mirela Bradvica
F04 | Izdavanje i kreiranje računa | Izdavanje i kreiranje računa služi za kreiranje,izdavanje i potencijalno storniranje računa | Iva Kordić
F05 | Upravljanje rezervacijama| Mogućnost da se obavi rezervacija stola, što se evidentira u sustavu | Iva Kordić
F06 | Naručivanje robe | Funkcionalnost služi za naručivanje robe, odnosno za kreiranje narudžbenica | Iva Kordić
F07 | Zaprimanje robe | Funkcionalnost služi za evidentrianje zaprimljene robe | Klara Šišić
F08 | Inventura | Funkcionalnost za proveđenje inventure | Klara Šišić
F09 | Statistika | Služi za generiranje raznih izvještaja o poslovanju kafića u nekom vremenskom periodu | Klara Šišić


