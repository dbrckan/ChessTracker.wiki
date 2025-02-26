**Tehnička dokumentacija za ChessTracker <br>**
_Softver za šahovsko rangiranje igrača <br>_
**Kolegij:** Razvoj programskih proizvoda <br>
**Akademska godina:** 2024./2025. <br>
**Autor:** Nika Antolić, Luka Baksa, David Brckan, Tomislav Ćosić <br>
**Datum:** prosinac 2025. godine <br>
***

# 1. Specifikacija korisničkih zahtjeva
## 1.1. Uvod
Autor: _David Brckan_ <br>
### 1.1.1. Svrha
Ovaj dokument je specifikacija softverskih zahtjeva čija je svrha pomoći svim korisnicima aplikacije ChessTracker. Dokument je namijenjen zaposlenicima šahovskog saveza, sucima, organizatorima šahovskih turnira, članovima šahovskih klubova te samim igračima. Administratori šahovskog saveza moći će kreirati korisničke profile šahovskih klubova i sudaca, korisnici u šahovskim klubovima kreirat će korisničke profile svojih igrača, a svi će moći pregledavati informacije o igračima i rezultatima turnira. Šahovski klubovi moći će prijaviti svoje igrače na turnire kao što će igrači to moći učiniti i samostalno, a organizatori turnira moći će upravljati turnirima od organizacije istih do prikaza konačnih rezultata. Dokument zadrži detaljno obrazložene funkcionalne i nefunkcionalne zahtjeve zahtjeve koji su namijenjeni timu koji radi na projektu:
* Nika Antolić
* Luka Baksa
* David Brckan
* Tomislav Ćosić

Također, dokument ima svrhu praćenja napretka u fazi izrade aplikacije kao i kod validacije i verifikacije iste. Dokument je pisan na način da bude razumljiv krajnjim korisnicima.


#### 1.1.2. Opseg
ChessTracker je inovativna desktop aplikacija dizajnirana za rangiranje šahovskih igrača, namijenjena šahovskim klubovima, organizatorima turnira (šahovskom savezu), sudcima i samim šahistima. Ova aplikacija pojednostavljuje proces praćenja rang-liste i upravljanja rejtingom, omogućavajući korisnicima brz i jednostavan uvid u statistiku i rezultate. Cilj aplikacije je unaprijediti organizaciju šahovskih natjecanja te olakšati vođenje evidencije o igračima, partijama i njihovim rezultatima.  Riječ je o softveru koji se “razvija od nule”, a koji će omogućiti upravljanje igračima, upravljanje turnirima, prijavu igrača i klubova na turnire kao i upravljanje Samim turnirima, od generiranja parova, evidencije rezultata do prikaza rang lista. Također, softver će računati rejtinge za igrače, a omogućit će i pregled informacija o igračima te pretraživanje igrača i turnira. Ovo softversko rješenje ukomponirat će sve potrebne funkcionalnosti za šahovski svijet u jednu aplikaciju te će omogućiti jednostavno upravljanje i organizaciju šahovskih turnira, vođenje evidencije o igračima, a postojat će mogućnost pretraživanja igrača i turnira.

#### 1.1.3. Definicije, akronimi i skraćenice
* ChessTracker – naziv softverskog rješenja.
* Administrator – projektni tim i osobe u šahovskom savezu koje će moći kreirati šahovske klubove i suce.
* Korisnici – svi koji koriste aplikaciju.
* Igrači – šahisti.

#### 1.1.4. Reference
Smjernice za izradu dokumentacije iz kolegija Razvoj programskih proizvoda [Na internetu]. Dostupno na: https://elf.foi.hr/pluginfile.php/195419/mod_resource/content/2/Smjernice%20za%20izradu%20dokumentacije.pdf

#### 1.1.5. Struktura dokumenta
_Poglavlje 1.2._ opisuje perspektivu _ChessTracker_ aplikacije te objašnjava način funkcioniranja iste s jasno navedenim i ukratko opisanim funkcionalnostima. Također, ovo poglavlje objašnjava koja su ograničenja navedenog sustava.

_Poglavlje 1.3._ sadrži detaljno razrađene funkcionalne zahtjeve na temelju kojih se može jasno shvatiti način funkcioniranja sustava ChessTracker.

_Poglavlje 1.4._ ukratko opisuje nefunkcionalne zahtjeve.

_Poglavlje 2._ opisuje dizajn softverskog sustava. U navedenom poglavlju detaljno su razrađene sve funkcionalnosti sustava ChessTracker pomoću detaljno razrađenih specifikacija slučajeva korištenja, dijagrama klasa, dijagrama podataka, skica ekrana i dijagrama aktivnosti koji opisuju pojedine funkcionalnosti. 

_Poglavlje 3._ sadrži i opisuje kompletan model podataka.

_Poglavlje 4._ sadrži i opisuje kompletan dijagram klasa.

_Poglavlje 5._ prikazuje i opisuje arhitekturu sustava ChessTracker.

### 1.2. Općeniti opis
#### 1.2.1. Perspektiva proizvoda
Softversko rješenje ChessTracker u potpunosti je samostalno rješenje koje objedinjuje sve potrebne funkcionalnosti vezane uz šah te predstavlja novi sustav kojeg će koristiti svi dionici šahovskog svijeta. Aplikacija će se koristiti na Microsoft Windows operacijskom sustavu, a koristi MS SQL bazu podataka.

#### 1.2.2. Funkcije proizvoda
Glavne funkcije:
* **Autentifikacija korisnika** – podrazumijeva kreiranje korisničkih računa za šahovske klubove i suce koje kreira šahovski savez. Također, odnosi se i na prijavu svih korisnika u aplikaciju ChessTracker.
***

* **Upravljanje igračima** – klubovi kreiraju korisničke račune svojih igrača te mogu uređivati i deaktivirati iste ako neki igrač više nije član kluba.
***

* **Upravljanje turnirima** – šahovski savez može dodavati, uređivati i brisati turnire.
***

* **Prijava igrača i klubova na turnir** – klubovi mogu prijaviti svoje igrače na turnire, a igrači se i samostalno mogu prijaviti na turnire.
***

* **Generiranje parova** – aplikacija omogućuje nasumično kreiranje parova po kolima.
***

* **Evidencija rezultata partija** – suci mogu unositi i ažurirati rezultate odigranih partija.
***

* **Prikaz rang liste turnira** – sudac može generirati izvješća o igračima i odigranim turnirima.
***

* **Izračun rejtinga** – aplikacija omogućuje automatski preračun rejtinga igrača nakon unosa rezultata partije koristeći odgovarajuće FIDE formule.
***

* **Pretraživanje igrača i turnira** – svi korisnici mogu pretraživati igrače i turnire.
***

* **Pregled informacija o igračima** – aplikacija omogućuje prikaz osnovnih informacija o igračima kao što su ime, prezime, rejting, nacionalnost, povijest partija.
***

* **Generiranje izvještaja o igračima** – administrator generira izvještaje o broju registriranih šahista, statistika igrača i broju registriranih šahista.
***

* **Pregled svih turnira** – aplikacija omogućuje svim korisnicima prikaz nadolazećih i prošlih turnira s informacijama za pojedine turnire.  
***

#### 1.2.3. Karakteristike korisnika
**Administrator**

* Karakteristike: Visoka razina informatičkog obrazovanja i razumijevanje funkcionalnosti softvera.
* Razlike: Najviše ovlasti i pristup, upravljanje korisničkim računima klubova, igrača, sudaca.

**Korisnik iz kluba**

* Karakteristike: Osnovna razina informatičkog obrazovanja i razumijevanje funkcionalnosti softvera.
* Razlike: Manje ovlasti od administratora, ima mogućnost kreiranja korisničkih računa za igrače kluba i prijavu igrača na turnir.

**Sudac**

* Karakteristike: Osnovna razina informatičkog obrazovanja i razumijevanje funkcionalnosti softvera.
* Razlike: Manje ovlasti od administratora, ima mogućnost upravljanja turnirima i evidencijom rezultata.

**Igrač**

* Karakteristike: Niska razina informatičkog obrazovanja i razumijevanje funkcionalnosti softvera.
* Razlike: Najmanje ovlasti, ima mogućnost pretraživanja igrača i turnira kao i pregled informacija o istima te ima mogućnost prijaviti se na turnir.

#### 1.2.4. Ograničenja
Aplikacija ograničava pristup pomoću definiranja uloga administrator, korisnik iz kluba, sudac i igrač, a aplikacija ima implementiran proces autentifikacije prije korištenja iste. Aplikacija je dostupna samo na desktop računalima s operacijskim sustavom Microsoft Windows. Aplikacija je prilagođena GDPR regulativama. Aplikacija radi s osobnim podacima, ali pristup istima je reguliran ulogama u aplikaciji.

#### 1.2.5. Pretpostavke i ovisnosti
Softversko rješenje ChessTracker podložno je promjenama vezano uz promjene zakonskih regulativa GDPR-a.

#### 1.2.6. Ostalo
Nema ostalih aspekata problemske domene.

### 1.3. Funkcionalni zahtjevi

#### FZ01 - Autentifikacija korisnika
Autor: _David Brckan_ <br>
Identifikator | FZ01
-|-
**Zahtjev** | Sustav će omogućiti autentifikaciju korisnika.
**Obrazloženje** | Za pristup aplikaciji korisnik mora imati korisnički račun kojeg kreira administrator. Administrator je šahovski savez koji može kreirati korisničke račune klubova I sudaca. Korisnik se u sustav prijavljuje pomoću e-maila i lozinke koju je definirao administrator.
**Način provjere** | **Testni scenarij 1**: Šahovski savez dodaje novi klub u sustav. **Provjera 1**: Klub je dodan u sustav.  **Testni scenarij 2**: Korisnik se prijavljuje u sustav pomoću e-maila i lozinke. **Provjera 2**: Korisnik ima pristup funkcionalnostima aplikacije ovisno o njegovoj ulozi.
**Prioritet [1-5]** | 4
**Izvor/Porijeklo** | Šahovski savez.

#### FZ02 - Upravljanje igračima
Autor: _Nika Antolić_ <br>
Identifikator | F02 |
--- | ---
Zahtjev | Sustav će omogućiti klubu dodavanje i uređivanje računa šahovskih igrača, uz mogućnost deaktivacije računa igrača koji više nisu članovi kluba. |
Obrazloženje | Upravljanje računima šahovskih igrača ključno je za održavanje točnih podataka o članstvu i pristupu klupskim resursima. Prilikom dodavanja igrača, klub unosi osobne podatke i generira korisničko ime i lozinku za igrača, omogućujući mu pristup aplikaciji. Dodavanje, uređivanje i deaktivacija računa omogućuju klubu učinkovitu administraciju, kao i osiguranje da samo aktivni članovi mogu koristiti funkcionalnosti aplikacije. Deaktivacija računa igrača koji više nisu aktivni članovi kluba znači da igrač više neće moći sudjelovati u novim aktivnostima, prijaviti se u aplikaciju ili pristupiti klupskim resursima, ali njegova povijest partija, rezultati i postignuća bit će sačuvani u sustavu. Na taj način klub ne gubi važne podatke, ali istovremeno osigurava da samo aktivni igrači mogu sudjelovati u tekućim događajima i novim partijama. |
Način provjere | **Testni scenarij 1:** Klub dodaje novog šahovskog igrača u sustav <br> **Provjera 1:** Novi igrač je ispravno dodan u sustav i može pristupiti odgovarajućim podacima nakon prijave u aplikaciju s korisničkim imenom i lozinkom. <br> **Testni scenarij 2:** Klub uređuje račun postojećeg šahovskog igrača (pr. promjena osobnih podataka) <br> **Provjera 2:** Promjene su ispravno pohranjene i prikazuju se u korisničkom računu igrača  <br> **Testni scenarij 3:** Klub deaktivira račun igrača koji više nije član kluba <br> **Provjera 3:** Igrač više ne može sudjelovati u novim aktivnosti (pr. prijava na turnir) niti se prijaviti u aplikaciju. Njegov račun i svi podaci (povijest partija, rezultati, postignuća) ostaju sačuvani u sustavu i nisu izbrisani. |
Prioritet | 2 |
Izvor/Podrijetlo | Klub |

#### FZ03 - Upravljanje turnirima
Autor: _Luka Baksa_ <br>
Identifikator | FZ03
-|-
**Zahtjev** | Sustav će omogućiti šahovskom savezu upravljanje turnirom.
**Obrazloženje** | Aplikacija omogućuje šahovskom savezu dodavanje, ažuriranje te brisanje postavljenih turnira. Navodi se vrijeme, datum, lokacija, tip turnira, broj kola (rundi) i vrijeme igranja jedne partije.
**Način provjere** | **Testni scenarij 1**: Šahovski savez upravlja turnirom. **Provjera 1**: Šahovski savez ima ovlasti upravljanja turnirom, može kreirati, brisati i ažurirati turnir. **Testni scenarij 2**: Bilo kakav drugi tip korisnika pokušava upravljati turnirom **Provjera 2**: Aplikacija ne dopušta korisniku da upravlja turnirom.
**Prioritet [1-5]** | 5
**Izvor/Porijeklo** | Šahovski savez.

#### FZ04 - Prijava igrača i klubova na turnir
Autor: _David Brckan_ <br>
Identifikator | FZ04
-|-
**Zahtjev** | Sustav će omogućiti prijavu igrača i klubova na turnir ako se već nisu prijavili na isti.
**Obrazloženje** | Aplikacija omogućuje klubu da se prijavi za nadolazeći turnir, klub odabire određene sudionike koji će prisustvovati. Isto tako, igračima je omogućeno da se sami prijave na određene turnire gdje nije potrebno igranje u klubu.
**Način provjere** | **Testni scenarij 1**: Klub se prijavljuje na turnir uz odabir članova kluba koji će sudjelovati na turniru. **Provjera 1**: Klub i članovi prijavljeni su na turnir što im je vidljivo u sustavu. **Testni scenarij 2**: Korisnik bez kluba prijavljuje se na turnir. **Provjera 2**: Korisniku je u sustavu vidljivo da je prijavljen na turnir. **Testni scenarij 3**: Korisnik bez kluba prijavljuje se na turnir. **Provjera 3**: Korisniku je u sustavu vidljivo da je prijavljen na turnir.
**Prioritet [1-5]** | 3
**Izvor/Porijeklo** | Šahovski savez.

#### FZ05 - Generiranje parova
Autor: _Luka Baksa_ <br>
Identifikator | FZ05
-|-
**Zahtjev** | Sustav će omogućiti generiranje parova (kola) tijekom turnira.
**Obrazloženje** | Sustav mora generirati parove na temelju trenutnih rezultata igrača u skladu s pravilima turnira. Na početku turnira, parovi se generiraju prema unaprijed definiranim pravilima, dok se u sljedećim kolima parovi određuju na osnovu osvojenih bodova, uz izbjegavanje ponavljanja istih susreta između istih igrača.
**Način provjere** | Provjeriti generirane parove na početku i u sljedećim kolima te osigurati da slijede pravila i izbjegavaju ponavljanje istih susreta.
**Prioritet [1-5]** | 5
**Izvor/Porijeklo** | Šahovski savez.

#### FZ06 - Evidencija rezultata partija
Autor: _Tomislav Ćosić_
Identifikator|FZ06
-|-
**Zahtjev** | Sustav će omogućiti sudcima evidentiranje i ažuriranje rezultata partija
**Obrazloženje** |Sudcu je omogućeno unošenje evidencije rezultata partija za pojedino kolo željenog turnira. Za pojedinu partiju unutar kola može se definirati par igrača koji je sudjelovao u njoj te konačni rezultat. U slučaju da se radi o ekipnom natjecanju, sudac može definirati klub te parove igrača koji su sudjelovali u partiji. Ako je unesao pogrešne podatke ili je došlo do promjene, sudac po potrebi može ažurirati unesene evidencije partija.
**Način provjere** | **Testni scenarij 1**: Sudac unosi evidenciju partije za turnir (pojedinačno natjecanje). **Provjera 1**: Prikazuje se par igrača i rezultat na popisu partija za odabrani turnir. **Testni scenarij 2**: Sudac ažurira evidenciju partije za turnir (pojedinačno natjecanje). **Provjera 2**: Prikazuje se ažurirani par igrača i rezultat na popisu partija za odabrani turnir. **Testni scenarij 3**: Sudac unosi evidenciju partije za turnir (ekipno natjecanje). **Provjera 3**: Prikazuje se klub, parovi igrača i rezultat partije na popisu partija za odabrani turnir. **Testni scenarij 4**: Sudac ažurira evidenciju partije za turnir (ekipno natjecanje). **Provjera 4**: Prikazuje se ažurirani klub, parovi igrača i rezultat na popisu partija za odabrani turnir.  
**Prioritet [1-5]** | 1
**Izvor/Porijeklo** | Šahovski savez.

#### FZ07 - Prikaz rang-liste turnira
Autor: _Tomislav Ćosić_
Identifikator|FZ07
-|-
**Zahtjev** | Sustav će omogućiti sudcima generiranje rang-listi po završetku turnira
**Obrazloženje** | Na kraju svakog turnira, sudac ima mogućnost generiranja izvještaja u kojem će biti prikazana rang-lista svih igrača koji su sudjelovali na turniru. Igrači su rangirani s obzirom na njihov broj bodova, od najboljeg prema najgorem. U slučaju ekipnog natjecanja, može se generirati rang-lista klubova s obzirom na rezultate njihovih igrača.
**Način provjere** | **Testni scenarij 1**: Sudac generira rang-listu igrača za turnir (pojedinačno natjecanje). **Provjera 1**: Prikazana rang-lista igrača, poredanih od najboljeg prema najgorem s obzirom na njihove bodove. **Testni scenarij 2**: Sudac generira rang-listu klubova za turnir (ekipno natjecanje). **Provjera 2**: Prikazana rang-lista klubova, poredanih od najboljeg prema najgorem s obzirom na njihove bodove.
**Prioritet [1-5]** | 1
**Izvor/Porijeklo** | Šahovski savez

#### FZ08 - Izračun rejtinga
Autor: _Nika Antolić_ <br>
Identifikator| F08 |
--- | ---
Zahtjev | Sustav će omogućiti automatski preračun rejtinga igrača nakon unosa rezultata partije koristeći odgovarajuću FIDE formulu. |
Obrazloženje | Izračun rejtinga prema FIDE pravilima ključno je za točnost i pravednost rangiranja šahovskih igrača. Automatski izračun rejtinga smanjuje mogućnost ljudskih pogrešaka i osigurava da se rezultati partija brzo i točno reflektiraju u igračevom rejtingu. Ova funkcionalnost omogućava sustavu da automatski ažurira i prilagođava rejtinge nakon svakog unosa rezultata, što osigurava točan odraz trenutne snage igrača. Primjernom FIDE formula za izračun rejtinga, sustav uzima u obzir različite varijable kao što su postojeći rejting igrača, prosječni rejting protivnika, postignuti rezultat, ishod partije (pobjeda, poraz ili remi). Automatizacija ovog procesa ubrzava ažuriranje rang liste, čime se omogućuje brže donošenje odluka i praćenje napretka igrača. |
Način provjere | **Testni scenarij 1:** Unos rezultata partije između dva šahovska igrača <br> **Provjera 1:** Nakon unosa rezultata, izračunati rejting za oba igrača mora biti točno izračunat prema FIDE formulama. Novi rejtinzi moraju biti prikazani na rang listi. <br> **Testni scenarij 2:** Unos rezultata s različitim rezultatima (pobjeda, poraz, remi) <br> **Provjera 2:** Rejting igrača mora se ispravno prilagoditi ovisno o rezultatu partije, uzimajući u obzir početni rejting i FIDE pravila za preračun rejtinga. Novi rejting igrača treba biti vidljiv na rang listi. | 
Prioritet | 1 |
Izvor/Podrijetlo | Šahovski savez |

#### FZ09 - Pretraživanje igrača i turnira
Autor: _David Brckan_ <br>
Identifikator | FZ09
-|-
**Zahtjev** | Sustav će omogućiti pretraživanje igrača i turnira ako postoje u sustavu.
**Obrazloženje** | Aplikacija omogućuje pretraživanje igrača unosom prezimena, naziva kluba, CRO ID-u te isto tako omogućuje pretraživanje turnira prema njihovom nazivu, datumu.
**Način provjere** | **Testni scenarij 1**: Korisnik želi pretražiti turnir prema nazivu. **Provjera 1**: Korisniku se prikazuje turnir ili turniri koji se podudaraju s unesenim nazivom. **Testni scenarij 2**: Korisnik pretražuje igrače koji pripadaju nekom klubu tako što unosi naziv kluba. **Provjera 2**: Korisniku se prikazuje popis igrača koji su članovi kluba prema unesenom nazivu. **Testni scenarij 3**: Korisnik pretražuje turnire prema datumu održavanja. **Provjera 3**: Korisniku se prikazuju svi turniri koji se održavaju na datum kojeg je unio.
**Prioritet [1-5]** | 2
**Izvor/Porijeklo** | Šahovski savez.

#### FZ10 - Pregled informacija o igračima
Autor: _Tomislav Ćosić_
Identifikator|FZ10
-|-
**Zahtjev** | Sustav će omogućiti pregled informacija o pojedinim igračima
**Obrazloženje** | Omogućeno je pregledavanje informacija o igračima koji su prethodno dodani u sustavu. Prikazuju se osnovne informacije poput imena, prezime, ratinga, kluba i nacionalnosti igrača. Osim toga može se pregledavati i povijest svih partija u kojima je igrač sudjelovao, a evidentirane su u sustavu.
**Način provjere** | **Testni scenarij 1**: Korisnik odabire igrača nakon pretraživanja. **Provjera 1**: Na ekranu se prikazuju podaci odabranog igrača. **Testni scenarij 2**: Korisnik otvara pregled povijesti partija za odabranog igrača. **Provjera 2**: Na ekranu se prikazuje popis turnira i partija u kojima je sudjelovao odabrani igrač.
**Prioritet [1-5]** | 1
**Izvor/Porijeklo** | Šahovski savez

#### FZ11 - Generiranje izvještaja o igračima
Autor: _Nika Antolić_ <br>
Identifikator | F11 |
--- | ---
Zahtjev | Sustav će omogućiti šahovskom savezu generiranje izvještaja o broju registriranih šahista, statistici igrača (rejting, broj odigranih partija) te statistici kluba (broj igrača, datum osnivanja). |
Obrazloženje | Generiranje izvještaja o igračima omogućuje šahovskom savezu uvid u važne informacije o broju registriranih šahista, njihovom rejtingu i broju odigranih partija te ima uvid u statistiku klubova. Šahovski savez treba imati mogućnost brzog i jednostavnog pristupa podacima o broju registriranih šahista, kao i statistici klubova i igrača. Ovi izvještaji pomažu u praćenju napretka igrača, analizi njihovih performansi i donošenju odluka temeljenih na podacima. Također, izvještaji mogu biti korisni za izvještavanje nadređenih ili za administrativne potrebe kluba ili samog saveza. |
Način provjere | **Testni scenarij 1:** Šahovski savez generira izvještaj o broju registriranih šahista <br> **Provjera 1:** Izvještaj ispravno prikazuje ukupan broj registriranih šahista u sustavu <br> **Testni scenarij 2:** Šahovski savez generira izvještaj o statistici kluba (broj registriranih članova, datum osnivanja) <br> **Provjera 2:** Izvještaj ispravno prikazuje naziv kluba, broj igrača te datum osnivanja. |
Prioritet | 3 |
Izvor/Podrijetlo | Šahovski savez |

#### FZ12 - Pregled svih turnira
Autor: _Luka Baksa_ <br>
Identifikator | FZ12
-|-
**Zahtjev** | Sustav će omogućiti korisnicima pregled svih turnira.
**Obrazloženje** | Pregled turnira omogućava korisnicima lakši pristup informacijama o prošlim i budućim turnirima. Ovo pomaže u praćenju rezultata, pripremi za nadolazeće događaje i organizaciji turnira.
**Način provjere** | **Testni scenarij 1**: Nadolazeći turniri. **Provjera 1**: Provjeriti da li je turnir u statusu "nadolazeći". Ako je u tom statusu, provjeriti da se prikazuju samo prijavljeni turniri i igrači. **Testni scenarij 2**: Prošli turnir **Provjera 2**: Provjeriti da li je turnir u statusu "prošli". Ako je, prikazati rang listu sa bodovima za turnir.
**Prioritet [1-5]** | 5
**Izvor/Porijeklo** | Šahovski savez.
### 1.3.1. Dinamika realizacije zahtjeva
Svi navedeni zahtjevi bit će realizirani u inicijalnoj verziji softvera.

### 1.4. Nefunkcionalni zahtjevi
Autor: _Nika Antolić_ <br>
<br>
**Izgled softvera** <br>
**NFZ-1**-  Sustav će interakciju s korisnikom provoditi preko grafičkog sučelja. <br>
**NFZ-2**– Sustav će imati jednostavne i intuitivne kontrole i sučelje, s jasno označenim gumbima i funkcijama, kako bi korisnici svih razina iskustva mogli lako koristiti sustav.
<br>
<br>
**Upotrebljivost sustava** <br>
**NFZ-3** – Sustav će biti jednostavan za korištenje te bi svi korisnici, bez obzira ne tehničko znanje, trebali moći obaviti osnovne funkcije <br>
**NFZ-4** – Sustav će smanjiti mogućnost korisničkih pogrešaka u radu s aplikacijom implementiranjem validacija i uputa za unos podataka <br>
 <br>
**Performanse softvera** <br>
**NFZ-5** – Sustav će omogućiti da svi rezultati i rejtinzi budu ažurirani u stvarnom vremenu, a svi statistički podaci bit će točno prikazani odmah nakon unosa <br> 
<br>
**Izvođenje softvera i okruženja** <br>
**NFZ-6** – Sustav treba raditi na računalima s instaliranim Windows 10 ili novijim operacijskim sustavom <br>
 <br>
**Sigurnost i privatnost** <br>
**NFZ-7** – Sustav će upotrebljavati podatke o korisnicima u skladu s odredbama GDPR-a. <br>
**NFZ-8** – Sustav će omogućiti privatnost korisnika tako da će svaka uloga imati pristup samo onim podacima koji su relevantni za njihove zadatke. Na primjer, suci neće moći uređivati podatke igrača, a šahovski savez neće biti u mogućnosti mijenjati rezultate.

# 2. Dizajn softverskog sustava
## 2.1. Opis slučajeva korištenja
Autor: _David Brckan_ <br> <br>
U slučaju korištenja postoje 4 korisnika koji generaliziraju samog korisnika, a to su šahovski savez (administrator), šahovski klub, igrač i sudac. Svi korisnici moraju se prijaviti u sustav ChessTracker kako bi mogli koristiti funkcionalnosti istog kako je i navedeno u FZ1 - autentifikacija. Također, autentifikacija implementira i funkcionalnost kreiranja šahovskog kluba i suca koju obavlja šahovski savez kao što je i prikazano na dijagramu slučajeva korištenja. Nadalje, FZ2 nalaže implementaciju upravljanja igračima gdje šahovski klub može obavljati tu funkcionalnost koju proširuju funkcionalnosti za kreiranje igrača, ažuriranje podataka o igraču i deaktivacija igrača što je također prikazano na ovome dijagramu. Potom, FZ3 navodi funkcionalnost upravljanja turnirima koju proširuju dodavanje turnira, uređivanje podataka o turniru i brisanje turnira, a jedino šahovski savez ima mogućnost koristiti navedenu funkcionalnost. Na dijagramu slučajeva korištenja također je prikazano da šahovski klub može prijaviti svoje članove na turnir, a igrač se može i samostalno prijaviti na turnir kao što je objašnjeno u FZ4. Sudac može koristiti funkcionalnosti evidentiranja rezultata i generiranja izvješća. Prema FZ9, aplikacija ChessTracker omogućava pretraživanje igrača i turnira koje proširuju pregled informacija o igraču, odnosno pregled turnira kao što je prikazano u dijagramu slučajeva korištenja. Dodatno, šahovski savez može koristiti opciju generiranja izvještaja o igračima. 

[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Use_case.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Use_case.png)

## 2.2. Funkcionalnost 1
Autor: _David Brckan_ <br>
### 2.2.1 Specifikacija slučaja korištenja "Autentifikacija korisnika"
Naziv | Opis
-|-
**Naziv**| Autentifikacija korisnika
**Kratki opis** | Korisnik se prijavljuje u aplikaciju kako bi mogao koristiti istu, a šahovski savez registrira suce i šahovski klub.
**Sudionici**| Šahovski savez, šahovski klub, sudac, igrači.
**Okidači**| Šahovski klub ili sudac zatraži kreiranje korisničkog računa, korisnik se želi prijaviti u aplikaciju.
**Stanje sustava nakon uspješnog izvršenja** | Kreiran je korisnički račun. Korisnik je prijavljen u aplikaciju.
**Iznimke**| Pokušaj kreiranja korisničkog računa za korisnika koji već postoji u sustavu. Korisnik se pokušava prijaviti s netočnim podacima.
**Stanje sustava nakon pojave iznimke** | Ispisuje se obavijest o postojanju korisničkog računa te novi korisnički račun nije kreiran. Korisnik nije prijavljen u sustav te mu se prikazuje poruka o netočnim podacima.
**Standardni proces** | **A – šahovski savez kreira korisnički račun za šahovski klub**: (1)	Šahovski klub zatraži korisnički račun,  (2)	Šahovski savez otvara opciju za kreiranje šahovskog kluba, (3)	Sustav otvara formu za kreiranje šahovskog kluba, (4)	Šahovski savez unosi podatke o šahovskom klubu, (5)	Šahovski savez kreira šahovski klub, (6)	Sustav provjerava registraciju šahovskog kluba, (7)	Šahovski klub je kreiran. **B - šahovski savez kreira korisnički račun za suca**: (1)	Sudac zatraži korisnički račun, (2)	Šahovski savez otvara opciju za kreiranje suca, (3)	Sustav otvara formu za kreiranje suca, (4)	Šahovski savez unosi podatke o sucu, (5)	Šahovski savez kreira suca, (6)	Sustav provjerava registraciju suca, (7)	Sudac je kreiran. **C – korisnik se prijavljuje u aplikaciju**: (1)	Korisnik unosi podatke, (2)	Korisnik se prijavljuje u sustav, (3)	Sustav provjerava unesene podatke, (4)	Korisnik je prijavljen u sustav
**Alternativni procesi** | **A – šahovski savez kreira korisnički račun za šahovski klub**: (1-6) Isto kao i standardni procesi, (7') Sustav ispisuje pouku o već postojanom korisniku, (8') Šahovski savez ponavlja korake od 1 do 6. **B - šahovski savez kreira korisnički račun za suca**: (1-6) Isto kao i standardni procesi, (7') Sustav ispisuje poruku o već postojanom korisniku, (8') Šahovski savez ponavlja korake od 1 do 6. **C – korisnik se prijavljuje u aplikaciju**: (1-3) Isto kao i standardni procesi, (4') Sustav ispisuje poruku o netočnim podacima, (5') Korisnik ponavlja korake od 1 do 3.

### 2.2.2 Dijagram podataka za FZ1
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/ERAFZ01.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/ERAFZ01.png)

### 2.2.3 Dijagram klasa za FZ1
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Dijagram_klasa_Autentifikacija.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Dijagram_klasa_Autentifikacija.png)

### 2.2.4 Dijagram aktivnosti za FZ1 - "Kreiranje suca"
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Dijagram_aktivnosti_Autentifikacija_1.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Dijagram_aktivnosti_Autentifikacija_1.png)

### 2.2.5 Dijagram aktivnosti za FZ1 - "Prijava korisnika u sustav"
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Dijagram_aktivnosti_Autentifikacija_2.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Dijagram_aktivnosti_Autentifikacija_2.png)

### 2.2.6 Skica ekrana - "Prijava korisnika u sustav"
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Skica_ekrana_Autentifikacija_1.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Skica_ekrana_Autentifikacija_1.png)

### 2.2.7 Skica ekrana - "Početni zaslon šahovskog saveza"
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Skica_ekrana_Autentifikacija_2.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Skica_ekrana_Autentifikacija_2.png)

### 2.2.8 Skica ekrana - "Kreiranje šahovskog kluba"
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Skica_ekrana_Autentifikacija_3.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Skica_ekrana_Autentifikacija_3.png)

### 2.2.9 Skica ekrana - "Kreiranje suca"
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Skica_ekrana_Autentifikacija_4.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Skica_ekrana_Autentifikacija_4.png)

## 2.3. Funkcionalnost 2
Autor: _Nika Antolić_
### 2.3.1 Specifikacija slučaja korištenja "Upravljanje igračima"
Upravljanje igračima | F02 |
| ---- | -----|
Kratki opis | Sustav omogućuju klubu dodavanje, uređivanje i deaktivaciju računa šahovskih igrača. Dodani igrači dobivaju svoje korisničke podatke za prijavu u aplikaciju, dok deaktivirani igrači gube mogućnost prijave, ali njihovi podaci ostaju sačuvani. |
Sudionici | Klub, šahovski igrači  |
Okidač | Klub inicira akciju (dodavanje, uređivanje ili deaktivaciju) putem administrativnog sučelja. |
Iznimke | 1) Pokušaj dodavanja igrača s već postojećim korisničkim imenom <br> 2) Neuspjeh pri spremanju izmjena zbog tehničke greške ili nedostajućih obaveznih podataka <br> 3) Pokušaj deaktiviranja igrača koji je već deaktiviran |
Stanje sustava nakon pojave iznimke | Sustav ne primjenjuje promjene; vraća korisnika na sučelje s odgovarajućom porukom o pogrešci i omogućuje ispravak podataka. |
Standardni proces | **Dodavanje igrača:** <br> (1) Klub odabire opciju „Dodaj igrača“ <br> (2) Klub unosi osobne podatke igrača (ime, prezime, datum rođenja…) <br>(3) Klub kreira korisničko ime i lozinku <br> (4) Klub pritišće na gumb „Dodaj novog igrača“ <br> (5) Sustav pohranjuje podatke o novom igraču <br> (6) Sustav obavještava klub o uspješnom dodavanju <br> **Uređivanje igrača:** <br> (1) Klub odabire opciju „Uredi igrača“ <br> (2) Ažurira željene podatke o igraču  (pr. e-mail, adresu, kontakt) <br> (3) Klub pritišće na gumb „Spremi podatke“ <br> (4) Sustav provjerava unos te pohranjuje izmjene <br> (5) Sustav obavještava klub o uspješnom uređivanju <br> **Deaktivacija igrača:** <br> (1) Klub odabire igrača kojeg želi deaktivirati iz liste aktivnih igrača <br> (2) Klub pritišće na gumb „Deaktiviraj igrača“ te potvrđuje odluku <br> (3) Sustav onemogućuje prijavu deaktiviranog igrača u aplikaciju <br> (4) Povijest igrača (partije, rezultati, postignuća) ostaje sačuvana u sustavu |
Alternativni proces | **Dodavanje igrača:** <br> (1) Isto kao (1-2) <br> (2) Klub generira isto korisničko ime koje već postoji i sustavu <br> (3) Klub pritišće na gumb „Dodaj novog igrača“ <br> (4) Sustav prepoznaje duplicirano korisničko ime, sprječava radnju i prikazuje poruku o pogrešci <br> **Uređivanje igrača:** <br> (1) Isto kao (1-2) <br> (2) Klub pokušava unijeti nevažeće ili nepotpune podatke (pr. prazna polja, neispravan format e-mail adrese) <br> (3) Klub pritišće na gumb „Spremi podatke“ <br> (4) Sustav prepoznaje pogrešku u unosi i prikazuje poruku o pogrešci <br> **Deaktivacija igrača:** <br> (1) Isto kao (1-2) <br> (2) Klub pokušava deaktivirati igrača koji već nije aktivan u sustavu <br> (3) Sustav prepoznaje da je igrač već deaktiviran i prikazuje poruku o pogrešci |

### 2.3.2 Dijagram podataka za FZ2
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/upravljanje_igracima_era.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/upravljanje_igracima_era.png)
<br>

### 2.3.3 Dijagram klasa za FZ2
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/diajgramkl_upravljanjeIgracima.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/diajgramkl_upravljanjeIgracima.png)
<br>

### 2.3.4 Dijagram aktivnosti za FZ2
**Dodavanje novog igrača** <br>
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/dijagramakt_dodavanjeIgraca.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/dijagramakt_dodavanjeIgraca.png)
<br>
**Uređivanje odabranog igrača** <br>
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/dijagramakt_uredivanjeIgraca.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/dijagramakt_uredivanjeIgraca.png)
<br>
**Deaktiviranje igrača** <br>
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/dijagramakt_deaktivacijaIgraca.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/dijagramakt_deaktivacijaIgraca.png)
<br>
### 2.3.5 Skice ekrana
**Prikaz svih igrača** <br>
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/pregled_igraca.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/pregled_igraca.png)
<br>
**Dodavanje novog člana kluba** <br>
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/dodaj_igraca.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/dodaj_igraca.png)
<br>
**Uredi odabranog igrača** <br>
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/uredi_igraca.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/uredi_igraca.png)
<br>
**Deaktiviraj igrača** <br>
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/deaktiviraj_igraca.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/deaktiviraj_igraca.png)

## 2.4. Funkcionalnost 3
Autor: _Luka Baksa_
### 2.4.1 Specifikacija slučaja korištenja "Upravljanje turnirima"
Naziv | Opis
-|-
**Naziv**| Upravljanje turnirima
**Kratki opis** | Aplikacija omogućuje šahovskom savezu dodavanje, ažuriranje i brisanje turnira. Savez upravlja svim detaljima turnira, dok se klubovi i igrači mogu prijavljivati na iste kroz sustav.
**Sudionici**| Šahovski savez
**Okidači**| Šahovski savez želi kreirati, ažurirati ili obrisati turnir.
**Stanje sustava nakon uspješnog izvršenja** | Turnir je kreiran, ažuriran ili obrisan te vidljiv korisnicima u aplikaciji.
**Iznimke**| Neuspješno dodavanje, ažuriranje ili brisanje turnira zbog nedostatnih podataka ili greške u sustavu.
**Stanje sustava nakon pojave iznimke** | Turnir nije dodan, ažuriran ili obrisan te se prikazuje odgovarajuća poruka šahovskom savezu.
**Standardni proces** | A – šahovski savez upravlja turnirima: (1) Šahovski savez otvara opciju za kreiranje turnira, (2) Sustav prikazuje formu za unos podataka o turniru, (3) Šahovski savez unosi podatke (vrijeme, datum, lokacija, tip turnira, broj kola, trajanje partije), (4) Sustav sprema podatke o turniru, (5) Turnir je kreiran i vidljiv korisnicima. (6) Šahovski savez može ažurirati ili obrisati turnir prema potrebi koristeći odgovarajuće opcije u sustavu.
**Alternativni procesi** | A – šahovski savez upravlja turnirima: (1-3) Kao i standardni proces, (4') Sustav prijavljuje grešku (npr. nepotpuni podaci), (5') Šahovski savez ispravlja podatke i ponavlja unos ili odustaje od kreiranja turnira.
### 2.4.2 Dijagram podataka za FZ3
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/fz03_erd.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/fz03_erd.png)
### 2.4.3 Dijagram klasa za FZ3
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/fz03.jpg)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/fz03.jpg)
### 2.4.4 Dijagram slijeda za FZ3
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/fz03_1.jpg)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/fz03_1.jpg)
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/fz03_2.jpg)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/fz03_2.jpg)
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/fz03_3.jpg)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/fz03_3.jpg)

### 2.4.5 Skice ekrana
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/skica1_fz3.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/skica1_fz3.png)
<br>
## 2.5. Funkcionalnost 4
Autor: _David Brckan_ <br>
### 2.5.1 Specifikacija slučaja korištenja "Prijava igrača i klubova na turnir"
Naziv | Opis
-|-
**Naziv**| Prijava igrača i klubova na turnir
**Kratki opis** | Aplikacija omogućuje klubu da se prijavi za nadolazeći turnir, klub odabire određene sudionike koji će prisustvovati. Isto tako, igračima je omogućeno da se sami prijave na određene turnire gdje nije potrebno igranje u klubu.
**Sudionici**| Šahovski klub, igrač.
**Okidači**| Šahovski klub želi prijaviti svoje igrače na turnir, igrač se samostalno želi prijaviti na turnir.
**Stanje sustava nakon uspješnog izvršenja** |Igrači šahovskog kluba prijavljeni su na turnir. Igrač je prijavljen na turnir.
**Iznimke**| Pokušaj prijave igrača na turnir koji je već prijavljen.
**Stanje sustava nakon pojave iznimke** | Ispisuje se obavijest o nemogućnosti prijave igrača na turnir jer je već prijavljen na isti.
**Standardni proces** | **A – šahovski klub prijavljuje igrače na turnir**: (1) Šahovski klub odabire turnir, (2) Šahovski klub bira igrače koje će prijaviti na turnir, (3) Šahovski klub prijavljuje igrače na turnir, (4) Sustav provjerava prijavu, (5) Igrači su prijavljeni na turnir. **B – igrač se samostalno prijavljuje na turnir**: (1) Igrač odabire turnir, (2) Igrač se prijavljuje na turnir, (3) Sustav provjerava prijavu, (4) Igrač je prijavljen na turnir
**Alternativni procesi** | **A – šahovski klub prijavljuje igrače na turnir**: (1-4) Isto kao i standardni procesi, (5') Sustav šalje obavijest o već prijavljenom korisniku za turnir, (6') Šahovski klub ponavlja korake 1-4 bez prijave već prijavljenog korisnika, (7') Isto kao i standardni proces 5. **B – igrač se samostalno prijavljuje na turnir**: (1-3) Isto kao i standardni procesi, (4') Sustav šalje obavijest o već prijavljenom igraču za turnir, (5') Igrač provjerava prijavu na turnir

### 2.5.2 Dijagram podataka za FZ4
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/ERAFZ04.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/ERAFZ04.png)

### 2.5.3 Dijagram klasa za FZ4
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Dijagram_klasa_FZ4.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Dijagram_klasa_FZ4.png)

### 2.5.4 Dijagram slijeda za FZ4 - "Klub prijavljuje svoje članove na turnir"
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Dijagram_slijeda_FZ4_1.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Dijagram_slijeda_FZ4_1.png)

### 2.5.5 Dijagram slijeda za FZ4 - "Igrač se prijavljuje na turnir"
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Dijagram_slijeda_FZ4_2.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Dijagram_slijeda_FZ4_2.png)

### 2.5.6 Skica ekrana - "Igrač se prijavljuje na turnir"
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Skica_ekrana_FZ4_1.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Skica_ekrana_FZ4_1.png)

### 2.5.7 Skica ekrana - "Klub prijavljuje svoje članove na turnir"
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Skica_ekrana_FZ4_2.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Skica_ekrana_FZ4_2.png)


## 2.6. Funkcionalnost 5
Autor: _Luka Baksa_
### 2.6.1 Specifikacija slučaja korištenja "Generiranje parova"
Naziv | Opis
-|-
**Naziv**| Generiranje parova
**Kratki opis** | Aplikacija omogućuje šahovskom savezu kreiranje parova igrača za partije u svakom kolu turnira. Parovi se generiraju nasumično, uz uvjet da se isti igrači ne uparuju više puta tijekom turnira. Nakon unosa rezultata partija, automatski se generiraju parovi za sljedeće kolo.
**Sudionici**| Šahovski savez.
**Okidači**| Šahovski savez inicira generiranje parova za prvo kolo ili za sljedeće kolo nakon unosa rezultata partija prethodnog kola.
**Stanje sustava nakon uspješnog izvršenja** | Parovi za kolo su uspješno generirani i vidljivi šahovskom savezu u aplikaciji.
**Iznimke**| Nisu uneseni rezultati prethodnog kola, što onemogućuje generiranje novih parova. Sustav ne može generirati parove zbog greške u podacima (npr. neparan broj igrača bez zadane rezerve).
**Stanje sustava nakon pojave iznimke** | Sustav ispisuje poruku o grešci (npr. nepotpuni podaci ili greška u generiranju). Parovi za novo kolo nisu kreirani dok se greška ne otkloni.
**Standardni proces** | A – Generiranje parova za prvo kolo: (1) Šahovski savez inicira generiranje parova za prvo kolo, (2) Sustav nasumično uparuje igrače za prvo kolo uz uvjet da se ne igraju ponovljene partije, (3) Parovi su generirani i vidljivi u sustavu. B – Generiranje parova za sljedeće kolo: (1) Šahovski savez unosi rezultate partija prethodnog kola, (2) Sustav provjerava unesene rezultate, (3) Sustav generira nove parove za sljedeće kolo prema pravilima, (4) Parovi su generirani i vidljivi u sustavu.
**Alternativni procesi** | A – Generiranje parova za prvo kolo: (1-2) Kao i standardni proces, (3') Sustav prijavljuje grešku (npr. nedovoljan broj igrača), (4') Šahovski savez ispravlja podatke i ponavlja proces generiranja parova. B – Generiranje parova za sljedeće kolo: (1-2) Kao i standardni proces, (3') Sustav prijavljuje grešku (npr. nepotpuni rezultati prethodnog kola), (4') Šahovski savez ispravlja podatke i ponavlja unos rezultata ili generiranje parova.
### 2.6.2 Dijagram podataka za FZ5
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/fz05_erd.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/fz05_erd.png)

### 2.6.3 Dijagram klasa za FZ5
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/fz05.jpg)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/fz05.jpg)
### 2.6.4 Dijagram slijeda za FZ5
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/fz05_sq_diagram.jpg)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/fz05_sq_diagram.jpg)
### 2.6.5 Skice ekrana
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/skica2_fz5.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/skica1_fz5.png)
## 2.7. Funkcionalnost 6

Autor: _Tomislav Ćosić_
### 2.7.1 Specifikacija slučaja korištenja "Evidencija rezultata partija"
Naziv|Opis
-|-
Naziv|Evidencija rezultata partija
Kratki opis|Sudac može unositi rezultate pojedinih partija što uključuje informacije o igračima koji su sudjelovali u partiji. Sudac može po potrebi ažurirati evidencije partije.
Sudionici|Sudac 
Okidači|Sudac odabire turnir iz popisa evidentiranih turnira za koji želi evidentirati partije.
Preduvjet|Turnir je evidentiran u sustavu.
Stanje sustava nakon uspješnog izvršenja|Na popisu partija za pojedini turnir se nalazi novokreirana evidencija partije.
Iznimke| Nisu uneseni potrebni podaci kod kreiranja evidencije. Unesen par koji je već evidentiran za odabrano kolo.
Stanje sustava nakon pojave iznimke| Rezultati partije nisu evidentirani.
Standardni proces|(1) Sudac odabire turnir iz popisa evidentiranih turnira (2) Sudac otvara pregled evidencija za željeno kolo turnira (3) Odabir opcije "Unesi novu evidenciju" unutar odabranog kola (4) Odabir para igrača i kluba, ako se radi o ekipnom natjecanju, iz padajućeg izbornika (5) Unos rezultata partije za odabrani par igrača(6) Evidencija partije prikazana na popisu evidencija kola (7) Odabir "Ažuriraj evidenciju" unutar odabranog kola (8) Promjena željenih vrijednosti (9) Ažurirana evidencija partije na popisu 
Alternativni proces 1| (1)-(3) Isto kao kod standardnog (4') Sudac ne unosi sve potrebne podatke (5') Sustav javlja grešku i sprječava unos evidencije (4)-(9) Isto kao kod standardnog
Alternativni proces 2| (1)-(3) Isto kao kod standardnog (4') Sudac odabire par igrača koji su već evidentirani za to kolo (5') Sustav javlja grešku i sprječava unos evidencije (4)-(9) Isto kao kod standardnog

### 2.7.2 Dijagram podataka za FZ6
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Evidencija_partije_ERA.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Evidencija_partije_ERA.png)

### 2.7.3 Dijagram klasa za FZ6
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Dijagram%20klasa%20evidencija%20partije.jpg)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Dijagram%20klasa%20evidencija%20partije.jpg)

### 2.7.4 Dijagram slijeda za FZ6
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/8c4165f1021eefbe09dae0226a28045d41856682/Documentation/Dijagram%20slijeda%20evidencija%20partija.jpg)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/8c4165f1021eefbe09dae0226a28045d41856682/Documentation/Dijagram%20slijeda%20evidencija%20partija.jpg)

### 2.7.5 Skice ekrana
**Pregled evidencija**<br>
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/4ed93e592df664f883e8e0f4b2c930ef1f9d2999/Documentation/fz06.drawio.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/4ed93e592df664f883e8e0f4b2c930ef1f9d2999/Documentation/fz06.drawio.png)
<br>
**Dodavanje/azuriranje evidencije**<br>
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/4ed93e592df664f883e8e0f4b2c930ef1f9d2999/Documentation/fz06.1.drawio.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/4ed93e592df664f883e8e0f4b2c930ef1f9d2999/Documentation/fz06.1.drawio.png)
<br>

## 2.8. Funkcionalnost 7
Autor: _Tomislav Ćosić_
### 2.8.1 Specifikacija slučaja korištenja "Prikaz rang liste turnira"
Naziv|Opis
-|-
Naziv|Prikaz rang-liste turnira
Kratki opis|Sudac može generirati izvještaj koji će sadržavati rang-listu igrača turnira s obzirom na njihove rezultate partija. Ako se radi o ekipnom natjecanju, može generirati rang-listu klubova koji sudjeluju u turniru.
Sudionici|Sudac 
Okidači|Sudac odabire turnir iz popisa evidentiranih turnira za koji želi evidentirati partije.
Preduvjet|Turnir je evidentiran u sustavu. Evidentirane su sve partije za pojedini turnir.
Stanje sustava nakon uspješnog izvršenja|Generiran izvještaj koji sadrži rang-listu.
Iznimke| Pokušaj generiranja izvještaja za turnir s nepotpunom evidencijom partija.
Stanje sustava nakon pojave iznimke| Izvještaj nije generiran.
Standardni proces|(1) Sudac odabire turnir iz popisa evidentiranih turnira (2) Odabir "Generiraj rang-listu" (3) Otvara se prozor sa generiranom rang-listom igrača ili klubova, ako se radi o ekipnom natjecanju
Alternativni proces 1| (1') Sudac odabire turnir za koji nisu evidentirana sva kola (2) Isto kao kod standardnog (3') Sustav javlja grešku da nisu evidentirana sva kola za odabrani turnir i sprječava generiranje izvještaja

### 2.8.2 Dijagram podataka za FZ7
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Prikaz_rang-listi_ERA.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Prikaz_rang-listi_ERA.png)


### 2.8.3 Dijagram klasa za FZ7
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Dijagram%20klasa%20prikaza%20rang-liste.jpg)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Dijagram%20klasa%20prikaza%20rang-liste.jpg?raw=true)

### 2.8.4 Dijagram slijeda za FZ7
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/5b7c52707d984e87c726f7d82e822327bd75e189/Documentation/Dijagram%20slijeda%20prikaza%20rang-listi.jpg)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/5b7c52707d984e87c726f7d82e822327bd75e189/Documentation/Dijagram%20slijeda%20prikaza%20rang-listi.jpg)

### 2.8.5 Skice ekrana
**Rang-lista igrača**<br>
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/4ed93e592df664f883e8e0f4b2c930ef1f9d2999/Documentation/fz07.drawio.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/4ed93e592df664f883e8e0f4b2c930ef1f9d2999/Documentation/fz07.drawio.png)
<br>
**Rang-lista klubova**<br>
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/4ed93e592df664f883e8e0f4b2c930ef1f9d2999/Documentation/fz07.1.drawio.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/4ed93e592df664f883e8e0f4b2c930ef1f9d2999/Documentation/fz07.1.drawio.png)
<br>

## 2.9. Funkcionalnost 8
Autor: _Nika Antolić_
### 2.9.1 Specifikacija slučaja korištenja "Izračun rejtinga"
Izračun rejtinga | F08 |
| ---- | -----|
Kratki opis | Sustav automatski izračunava i ažurira rejting šahovskih igrača nakon unosa rezultata partije, koristeći odgovarajuću FIDE formulu. |
Sudionici | Sudac, šahovski igrači |
Okidač | Unos rezultata partije između dva šahovska igrača u sustav. |
Iznimke | 1) Neispravan unos rezultata (pr. neprepoznat rezultat, pogrešan broj bodova) |
Stanje sustava nakon pojave iznimke | Sustav neće izvršiti izračun rejtinga. Prikazat će pogrešku o pogrešci i omogućiti sudcu ispraviti unos rezultata. |
Standardni proces | (1) Sudac unosi rezultat partije između dva igrača (pobjeda, poraz, remi) <br> (2) Sustav uzima početni rejting oba igrača, prosječni rejting protivnika i ishod partije <br> (3) Sustav automatski izračunava nove rejtinge oba igrača koristeći FIDE formulu <br> (4) Sustav ažurira rejtinge igrača u bazi podataka i prikazuje ih na rang listi |
Alternativni proces | (1) Sudac unosi rezultat partije <br> (2) Sustav prepoznaje neispravan unos rezultata (pr. nerealizirani rezultat, netočan broj bodova) <br> (3) Sustav sprječava izračun rejtinga i prikazuje poruku o pogrešci |
Preconditions | Sudac mora biti prijavljen u aplikaciju te rezultati moraju biti ispravno uneseni |

### 2.9.2 Dijagram podataka za FZ8
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/era_model_izracunRejtinga.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/era_model_izracunRejtinga.png)
<br>

### 2.9.3 Dijagram slijeda za FZ8
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/dijagramslijeda_izracunRejtinga.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/dijagramslijeda_izracunRejtinga.png)
<br>


## 2.10. Funkcionalnost 9
Autor: _David Brckan_ <br>
### 2.10.1 Specifikacija slučaja korištenja "Pretraživanje igrača i turnira"
Naziv | Opis
-|-
**Naziv**| Pretraživanje igrača i turnira
**Kratki opis** | Aplikacija omogućuje pretraživanje igrača unosom prezimena, naziva kluba, CRO ID-a te isto tako omogućuje pretraživanje turnira prema njihovom nazivu, datumu.
**Sudionici**| Igrač, turnir.
**Okidači**| Korisnik želi pretražiti igrača, korisnik želi pretražiti turnire.
**Stanje sustava nakon uspješnog izvršenja** |Igrač pronađen. Turnir pronađen.
**Iznimke**| Pokušaj pretraživanja igrača koji ne postoji. Pokušaj pretraživanja turnira koji ne postoji.
**Stanje sustava nakon pojave iznimke** | Ispisuje se obavijest o netočnim podacima, odnosno ne postoji igrač/turnir koji zadovoljava unesene podatke za pretraživanje.
**Standardni proces** | **A – Korisnik pretražuje igrača**: (1) Korisnik unosi ime igrača, (2) Korisnik klikne na gumb pretraži, (3) Sustav pretražuje igrače prema unesenom imenu, (4) Sustav prikazuje popis igrača koji zadovoljavaju pojam pretrage. **B – Korisnik pretražuje turnire**: (1) Korisnik unosi naziv turnira, (2) Korisnik klikne na gumb pretraži, (3) Sustav pretražuje turnire prema unesenom nazivu, (4) Sustav prikazuje popis turnira koji zadovoljavaju pojam pretrage.
**Alternativni procesi** | **A – Korisnik pretražuje igrača**: (1-3) Isto kao i standardni procesi, (4') Sustav ispisuje poruku o nepostojanju igrača za uneseni pojam. **B – Korisnik pretražuje turnire**: (1-3) Isto kao i standardni procesi, (4') Sustav ispisuje poruku o nepostojanju turnira za uneseni pojam.

### 2.10.2 Dijagram podataka za FZ9
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/ERAFZ09.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/ERAFZ09.png)

### 2.10.3 Dijagram klasa za FZ9
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Dijagram_klasa_FZ9.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Dijagram_klasa_FZ9.png)

### 2.10.4 Dijagram aktivnosti za FZ9
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Dijagram_aktivnosti_FZ9.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Dijagram_aktivnosti_FZ9.png)

### 2.10.5 Skica ekrana
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Skica_ekrana_FZ9.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Skica_ekrana_FZ9.png)


## 2.11. Funkcionalnost 10
Autor: _Tomislav Ćosić_
### 2.11.1 Specifikacija slučaja korištenja "Pregled informacija o igračima"
Naziv|Opis
-|-
Naziv|Pregled informacija o igračima
Kratki opis|Prijavljeni korisnik može pregledavati osnovne informacije o odabranom igraču te povijest partija u kojima je sudjelovao
Sudionici|Korisnik
Okidači|Korisnik odabire igrača za kojeg želi pregledati informacije.
Preduvjet|Igrač je dodan u sustav. Pronađeno je ime igrača tijekom pretraživanja.
Stanje sustava nakon uspješnog izvršenja|Prikaz podataka o odabranom igraču.
Iznimke| Nije primjenjivo.
Stanje sustava nakon pojave iznimke| Nije primjenjivo.
Standardni proces|(1) Korisnik odabire igrača za kojeg želi pregledati informacije (2) Prikaz osnovnih informacija o igraču i evidentiranih partija i turnira u kojima je sudjelovao igrač

### 2.11.2 Dijagram podataka za FZ10
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Pregled_informacija_igraca_ERA.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Pregled_informacija_igraca_ERA.png)

### 2.11.3 Dijagram klasa za FZ10
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Dijagram%20klasa%20pregled%20informacija%20igraca.jpg)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/Dijagram%20klasa%20pregled%20informacija%20igraca.jpg)

### 2.11.4 Dijagram slijeda za FZ10
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/5b7c52707d984e87c726f7d82e822327bd75e189/Documentation/Dijagram%20slijeda%20pregled%20informacija%20igraca.jpg)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/5b7c52707d984e87c726f7d82e822327bd75e189/Documentation/Dijagram%20slijeda%20pregled%20informacija%20igraca.jpg)

### 2.11.5 Skice ekrana
**Informacije o igraču**<br>
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/4ed93e592df664f883e8e0f4b2c930ef1f9d2999/Documentation/fz10.drawio.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/4ed93e592df664f883e8e0f4b2c930ef1f9d2999/Documentation/fz10.drawio.png)
<br>

## 2.12. Funkcionalnost 11
Autor: _Nika Antolić_
### 2.12.1 Specifikacija slučaja korištenja "Generiranje izvještaja o igračima"
Generiranje izvještaja o igračima | F11 |
| ---- | -----|
Kratki opis | Sustav omogućuje šahovskom savezu generiranje izvještaja o broju registriranih šahista te njihovim statistikama (rezultati, rejting, povijest sudjelovanja).|
Sudionici | Administrator (šahovski savez) |
Okidač | Šahovski savez inicira generiranje izvještaja putem administrativnog sučelja. |
Iznimke | 1) Pokušaj generiranja izvještaja s nedostajućim podacima (nije odabran tip izvještaja) <br> 2) Tehnička greška pri generiranju izvještaja (npr. greška u bazi podataka) |
Stanje sustava nakon pojave iznimke | Sustav ne generira izvještaj. Prikazuje poruku o pogrešci i omogućuje korisniku da ispravi podatke ili pokuša ponovno. |
Standardni proces | (1) Šahovski savez odabire opciju „Generiraj izvještaj“ <br> (2) Šahovski savez odabire tip izvještaja (npr. broj registriranih šahista ili statistika igrača) <br> (3) Sustav prikuplja podatke o registriranim šahistima i njihovoj statistici <br> (4) Sustav generira izvještaj i prikazuje ga korisniku <br> (5) Šahovski savez preuzima izvještaj prema potrebi |
Alternativni proces | (1) Šahovski savez odabire opciju „Generiraj izvještaj“ <br> (2) Šahovski savez nije odabrao tip izvještaja <br> (3) Sustav prikazuje poruku o pogrešci |

### 2.12.2 Dijagram podataka za FZ11
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/izvjestaj_era.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/izvjestaj_era.png)
<br>

### 2.12.3 Dijagram klasa za FZ11
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/dijagramklasa_izvjestaj.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/dijagramklasa_izvjestaj.png)
<br>

### 2.12.4 Dijagram aktivnosti za FZ11
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/dijagramakt_izvjestaji.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/dijagramakt_izvjestaji.png)
<br>

### 2.12.5 Skice ekrana
**Izvještaj o registriranim korisnicima** <br>
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/registrirani_korisnici.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/registrirani_korisnici.png)
<br>

**Izvještaj o statistici igrača** <br>
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/statistika_igraca.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/statistika_igraca.png)
<br>

**Izvještaj o klubovima** <br>
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/statistika_kluba.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/statistika_kluba.png)
<br>

## 2.13. Funkcionalnost 12
Autor: _Luka Baksa_
### 2.13.1 Specifikacija slučaja korištenja "Pregled svih turnira"
Naziv | Opis
-|-
**Naziv**| Pregled svih turnira
**Kratki opis** | Aplikacija omogućuje šahovskom savezu pregled svih nadolazećih i prošlih turnira. Klikom na pojedini turnir prikazuju se dodatne informacije: za prošle turnire rang lista sudionika, a za nadolazeće turnire popis prijavljenih klubova i igrača.
**Sudionici**| Svi korisnici
**Okidači**| Korisnik otvara aplikaciju i odabire opciju za pregled turnira.
**Stanje sustava nakon uspješnog izvršenja** | Prikazan je popis svih turnira. Za odabrani turnir prikazane su detaljne informacije o turniru.
**Iznimke**| Sustav ne može prikazati informacije zbog tehničke greške ili nepotpunih podataka za pojedini turnir.
**Stanje sustava nakon pojave iznimke** | Prikazuje se poruka o grešci, a traženi podaci nisu prikazani.
**Standardni proces** | A – Pregled svih turnira: (1-2) Kao i standardni proces, (3') Sustav prijavljuje grešku (npr. podaci nisu dostupni), (4') Šahovski savez vraća se na popis turnira ili pokušava ponovno otvoriti detalje turnira nakon što se greška otkloni.
### 2.13.2 Dijagram podataka za FZ12
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/fz12_erd.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/fz12_erd.png)
### 2.13.3 Dijagram klasa za FZ12
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/fz12.jpg)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/fz12.jpg)
### 2.13.4 Dijagram slijeda za FZ12
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/fz12_1.jpg)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/fz12_1.jpg)
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/fz12_2.jpg)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/fz12_2.jpg)
### 2.13.5 Skice ekrana
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/skica3_fz12.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/skica3_fz12.png)

# 3. Kompletan model podataka
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/era_rpp.png)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/master/Documentation/era_rpp.png)

# 4. Kompletan dijagram klasa
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/5b7c52707d984e87c726f7d82e822327bd75e189/Documentation/Dijagram_klasa_potpuni.jpg)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/5b7c52707d984e87c726f7d82e822327bd75e189/Documentation/Dijagram_klasa_potpuni.jpg)

# 5. Arhitektura sustava
[![image](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/fb87ac7405dc14d4134c162a68071a55bebb070c/Documentation/arhitektura.jpg)](https://github.com/foivz/rpp24-nantolic22-dbrckan22-tcosic22-lbaksa22/blob/fb87ac7405dc14d4134c162a68071a55bebb070c/Documentation/arhitektura.jpg)