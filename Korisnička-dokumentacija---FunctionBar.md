**Korisnička dokumentacija**

**-aplikacija FunctionBar**

**1. Prijava u sustav**

U prvo polje unesite svoje korisnicko ime. U drugo polje unesite svoju lozinku. Ukoliko ste unijeli ispravne podatke, otvorit ce Vam se glavna forma aplikacije FunctionBar

Ukoliko unesete korisnicko ime koje ne postoji ili pogresnu lozinku, aplikacija ce Vas o tome obavijestiti te je potrebno ponovno unijeti korisnicko ime i lozinku.

**2. Glavna forma**

U gornjem dijelu prozora nalazi se izbornik, koji ce se formirati ovisno o trenutnoj prijavljenoj ulozi korisnickog racuna. 

Ukoliko ste se logirali s korisnickom ulogom "Korisnik", bit ce Vam vidljive sljedece funkcionalnosti: **Artikli, Rezervacije, Racuni  i Narudzbenice.** 

` `Ukoliko ste se logirali s korisnickom ulogom "Superkorisnik", bit ce Vam vidljive sljedece funkcionalnosti: 

**Artikli, Zaposlenici, Rezervacije, Racuni, Narudzbenice, Narucivanje robe, Inventura i Statistika.**

Klikom na jednu od opcija izbornika, otvorit ce Vam se pripadajuca forma. 

**3. Artikli**

Trenutno se nalazite u formi Artikli. Na lijevoj strani se nalazi popis svih vrsta artikala gdje se vidi naziv vrste artikla i njegova slika. Ovisno o odabiru vrste artikla, desno ce Vam se prikazati svi artikli koji pripadaju toj vrsti. 

Ukoliko zelite kreirati racun, odaberite zeljeni artikl te nakon toga odaberite zeljenu kolicinu koju mozete mijenjati pomocu gumbova + i - . Nakon toga, potrebno je pritisnuti gumb "Dodaj", nakon cega ce se odabran artikli prikazati u tablici ispod naslova: "Dodani artikli za racun". Ukupan iznos predstojeceg racuna prikazan je u desno od teksta "Ukupno". Nakon toga pritisnite na gumb "Kreiraj racun" i racun ce se automatski kreirati, tablica ce se osvjeziti te zatim mozete kreirati sljedeci racun.

Ukoliko zelite ukloniti artikl s popisa prije kreiranja racuna, oznacite zeljeni artikl i pritisnite gumb "Ukloni artikl"

Ukoliko niste prijavljeni s korisnickom ulogom "Administrator", sljedeci opis Vam nije dostupan i ne odnosi se na Vas.

Klikom na gumb "Unesi novi artikl", otvara se nova forma u kojoj je moguce unijeti novi artikl.

Klikom na gumb "Azuriraj artikl", otvara se forma gdje se nalaze detaljni podaci o odabranom artiklu.

Klikom na gumb "Izbrisi artikl", odabrani artikl ce se izbrisati iz sustava.

**3.1 Unesi Artikl**

`	`Trenutno se nalazite u formi Unesi artikl. Potrebno je unijeti odgovarajuce podatke za artikl koji zelite kreirati. Naziv, cijenu, kolicinu (koja moze biti 0) i normativ je potrebno rucno unijeti. 

`	`Kada kliknete na Vrstu artikla i Stopu poreza, otvorit ce Vam se padajuci izbornik iz kojega je moguce odabrati vrijednosti. 

Klikom na gumb "Spremi", artikl ce se unijeti u bazu i aktivna forma ce se zatvoriti te cete biti preusmjereni na formu "Artikli".

Klikom na gumb "Povratak", artikl se nece unijeti u bazu, aktivna forma ce se zatvoriti te cete biti preusmjereni na formu "Artikli".

**3.2 Azuriraj artikl**



`	`Trenutno se nalazite u formi "Podaci o artiklu". 

`	`Ukoliko zelite promijeniti odredena svojstva artiklu, potrebno je za: naziv, cijenu, kolicinu i normativ rucno unijeti nove vrijednosti. Za vrstu artikla i stopu poreza, potrebno je iz padajuceg izbornika odabrani novu vrijednost.

`	`Promijenit ce se samo one vrijednosti koje ste Vi promijenili, ostale ce ostati netaknute.

**4. Racuni**

`	`Trenutno se nalazite u formi "Racuni". 

`	`U tablici su Vam prikazani svi ispisani racuni na kojima se nalaze sljedeci podaci: Broj racuna, datum izdavanja, zaposlenik koji ga je izdao, svi artikli, cijene artikala, kolicina artikala, iznos te ID artikla. 

`             `Moguce se filtrirati racune prema tome jesu li oni aktivni ili stornirani. Ukoliko odaberete aktivne, prikazat ce vam se svi aktivni racuni. Ukoliko odaberete stornirane, prikazat ce vam se svi stornirani racuni. 

Ukoliko zelite stornirati racun, potrebno je odabrati zeljeni racun te nakon toga pritisnuti na gumb "Storniraj racun". Odabrani racun ce se stornirati te se tablica s popisom automatski osvjezava i stornirani racun se ne nalazi napopisu aktivnih racuna. 

**5. Narucivanje robe**

`	`Trenutno se nalazite na formi "Narucivanje robe". 

Na Vasoj lijevoj strani je moguce odabrati dobavljaca. Automatski ce se prikazati dobavljac "Badel" Ukoliko zelite odabrati drugog dobavljaca, klikom na Naziv, otvorit ce Vam se padajuci izbornik svih aktivnih dobavljaca. Ostale vrijednosti poput OIB-a, adrese, kontakta i IBAN-a ce se automatski popuniti na temelju odabranog dobavljaca. 

`	`Klikom na gumb "Dodaj artikl" , automatski ce biti dodane dvije stavke: padajuci izbornik Artikl iz kojega je moguce odabrati zeljeni artikl za narudzbu te Kolicina u koju upisujete koliko litara odabranog artikla zelite naruciti. 

`            `Klikom na crveni gumb "X", odabrani prozorcic za unos artikla i kolicine ce se automatski maknuti. 

`	`Klikom na gumb "Ukloni sve artikle", svi padajuci izbornici s artiklima i njihovim kolicinama ce biti izbrisane. Oprezno!

`	`Klikom na gumb "Naruci" , kreirat ce se nova narudzbenica s odabranim dobavljacem, artiklima i kolicinama.

**6. Upravljanje zaposlenima**

`	`Trenutno se nalazite na formi "Upravljanje zaposlenima".

U tablici vam je vidljiv popis svih zaposlenika i njihovih podataka.

Klikom na gumb "Azuriraj zaposlenika", otvara se forma u kojoj su Vam prikazani detalji o odabranom zaposleniku te je iste moguce izmijeniti.

Klikom na gumb "Izbrisi zaposlenika", aplikacija ce automatski izbrisati zaposlenika iz baze te akciju nije moguce vratiti!

Klikom na gumb "Unesi zaposlenika", otvara se nova forma u kojoj je potrebno unijeti podatke o novom zaposleniku, kao i njegov korisnicki racun/lozinku/ulogu.

**6.1. Detalji i azuriranje zaposlenika**

`	`Trenutno se nalazite u formi za pregled i azuriranje podataka zaposlenika. 

Prikazani su vam svi podaci  o odabranom zaposleniku. Ukoliko zelite izmijeniti neke podatke, potrebno je samo unutar polja unijeti nove zeljene podatke. 

Klikom na gumb Spremi, sve sto ste unijeli se automatski sprema te se zaposlenik azurira s novounesenim podacima. Ukoliko niste nista promijenili, podaci o zaposleniku ce ostati isti kao prije. 

Klikom na gumb "Povratak", forma ce se zatvoriti. 

**6.2. Unos novog zaposlenika**    

`	`Trenutno se nalazite u formi za dodavanje novog zaposlenika.

Kako bi unijeli novog zaposlenika, potrebno je ispuniti sva polja i zatim kliknuti na gumb "Dodaj zaposlenika". Sva polja moraju biti ispunjena, a ukoliko neko polje ima unesen neispravan podatak, aplikacija ce Vas o tome obavijestiti. Ukoliko je sve ispravno uneseno, zaposlenik ce biti kreiran i vidljiv u popisu zaposlenika.

Klikom na gumb "Povratak" forma se zatvara.

**7. Upravljanje rezervacijama**



`	`Trenutno se nalazite u formi "Upravljanje rezervacijama".

`	`U tablici su Vam prikazane sve rezervacijete njihovi podaci.

`	 `Klikom na gumb "Detalji", otvara se novaforma gdje je moguce azurirati i pogledati podatke o odabranoj rezervaciji.

`	`Klikom na gumb "Obrisi", odabranarezervacija se brise iz sustava.

`	`Klikom na gumb "Nova rezervacija", otvarase forma u kojoj je moguce unijeti novu rezervacij u u sustav.

**7.1. Detalji rezervacije**

`	`Trenutno se nalazite u formi za pregled informacija o trenutno odabranoj rezervaciji.

`	 `Prikazani su svi podaci o odabranojrezervaciji, a ukoliko zelite promijeniti podatke, potrebno je u polja upisati iodabrati zeljene podatke. Ukoliko ne zelite azurirati postojecu rezervaciju,potrebno je kliknuti na gumb "Povratak", cime ce se forma zatvoriti.

`	 `Ukoliko zelite spremiti promjene, potrebnoje kliknuti na gumb "Spremi", cime ce se rezervacija spremiti sa svim podacimakoje(ako) ste unijeli.



**7.2. Unos rezervacije**

`	`Trenutno se nalazite u formi za unos rezervacije

Kako bi unijeli novu rezervaciju, potrebno je ispuniti sva prikazana polja i kliknuti na gumb "Rezerviraj". Sva polja moraju biti ispunjena, a ukoliko neko polje ima unesen neispravan podatak, aplikacija ce Vas o tome obavijestiti. Ukoliko je sve ispravno uneseno, rezervacija ce biti kreirana, forma ce se zatvoriti i novounesena rezervacija ce biti vidljiva na popisu.



**8. Inventura**

Trenutno se nalazite na formi Inventura. 

Na formi se nalaze prazan prostor koji sluzi kao prazna inventurna lista, gumb "Dodaj artikl", gumb "Izbrisi sve" i gumb "Azuriraj".

Klikom na gumb "Dodaj artikl" se na inventurnu listu dodaje novi neodredeni artikl koji sadrzi padajuci izbornik, 

polje "Kolicina artikla u sustavu", prazno zakljucano polje "Trenutno stanje na skladistu" i polje "Razlika" koje sadrzi razliku prijasnja dva polja te crveni gumb X.

Dodati se moze neodreden broj artikla.

Klikom na padajuci izbornik se prikazuju svi artikli koje mozete odabrati. 

Klikom na zeljeni artikl se u polje "Kolicina artikla u sustavu" upisuje trenutna kolicina odabranog artikla i omogucuje se upis u polje "Trenutno stanje na skladistu". To polje je oznaceno krem bojom kada je prazno i kada se u njega moze upisivati. 

U polje "Trenutno stanje na skladistu" se smiju upisivati samo pozitivni brojevi. Upisom trenutnog stanja skladista u navedeno polje se u polju "Razlika" racuna razlika stanja odabranog artikla na skladistu i u sustavu.

Ako je razlicita kolicina artikla na skladistu i u sustavu, polje "Razlika" ce sadrzavati razliku i biti obojano crvenom bojom. Ako nema razlike onda ce biti obojano zelenom bojom i pisat ce "0". Klikom na polje "Razlika" se ispisuje poruka sa informacijom o stanjima artikla u sustavu i na skladistu.

Klikom na crveni gumb X se brise taj artikl iz inventurne liste.	

Klikom na gumb  "Ocisti listu" se brisu svi artikli iz inventurne liste.

Kada ste upisali sve zeljene artikle i njihove trenutne vrijednosti na skladistu, klikom na gumb "Azuriraj" se prikazuje dijaloski okvir za potvrdu azuriranja. Klikom na "DA" se azuriraju sva stanja odabranih artikla na sustavu u stanje na skladistu tih artikla, klikom na "NE" se vraca na trenutnu inventurnu listu.

Kada nije dodan ni jedan artikl na listu, prilikom klika na gumb "Azuriraj" se ispisuje poruka da nema artikla na formi. 

Ako je dodan artikl na listu gumbom "Dodaj artikl", ali mu nije odabran artikl iz padajuceg izbornika ili nije upisana kolicina artikla na skladistu, prilikom azuriranja se taj artikl preskace.

**9. Narudzbenica**

Trenutno se nalazite na formi Zaprimanje robe. 

Na formi se nalaze tablice "Narudzbenice" (lijevo) i "Stavke narudzbenice"(desno) , padajuci izbornik "Filtriraj" sa odabirima "Nezaprimljene" i "Zaprimljene" narudzbenice te dva gumba "Zaprimi" i "Obrisi".

Izbornik "Filtriraj" je prilikom dolaska na formu automatski postavljen na "Nezaprimljene" narudzbenice.

Nezaprimljene narudzbenice su one kod kojih roba nije zaprimljena, a zaprimljene narudzbenice su one kod kojih je roba vec zaprimljena.

Oba gumba "Zaprimi" i "Obrisi" su vidljiva samo kada su izborniku "Filtriraj" odabrane "Nezaprimljene" narudzbenice.

Odabirom narudzbenice u desnoj tablici prikazu sve stavke(artikli) koje sadrzava ta narudzbenica.

Ako postoji, automatski je odabrana prva narudzbenica u tablici.

Nakon odabira narudzbenice, klikom na gumb "Zaprimi" se kolicine svih artikla iz narudzbenice dodaju u kolicinu tih artikla u sustavu i ta se narudzbenica premjesta iz "Nezaprimljene" u "Zaprimljene".

Nakon odabira narudzbenice, klikom na gumb "Obrisi" se odabrana narudzbenica brise iz sustava.

**10. Statistika**

Trenutno se nalazite na formi Statistika.

Na formi se nalaze dnevna, tjedna i mjesecna zarada, tablica artikala kojih je najmanje na zalihi, top 6 najskupljih i top 6 najjeftinijih artikala te dva grafa koja detaljno prikazuju najprodavanije 

