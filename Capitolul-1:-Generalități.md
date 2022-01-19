# 1.1 RIPv2
* Protocolul de Rutare a informatiei(RIP) este un protocol de rutare tip distanță-vector care presupune utilizarea ca metrică de rutare a numărului de pași de rutat, numit și hop count. Acest protocol previne apariția buclelor de rutare, utilizând o valoare limită maximă ca numar de pași de rutare pe calea de la sursă la destinație, această limită fiind în general 15
* RIP este utilizat în scopul schimbului de informații de rutare între routerele dinamice pe rețelele IP(Internet Protocol) sau IPX(Internetwork Packet Exchange). Acesta a fost conceput în anul 1980 pentru a fi utilizat împreună cu protocolul XNS(Xerox Network System), dar cel mai frecvent este utilizat în rețelele de internet TCP/IP de dimensiuni mici și mijlocii
# 1.2 Concepte de bază
  *  Întreaga tabelă de rutare este trimisă la toate routerele conectate din 30 în 30 de secunde;
*    RIPv2 aduce în plus față de RIPv1 posibilitatea de a transmite și informația de subrețea suportând astfel adresarea CIDR. Pentru a evita încărcarea inutilă a gazdelor ce nu sunt implicate în procesul de rutare, ruterele vor transmite tabela de rutare doar routerelor adiacente utilizând o adresă de tip multicast, 224.0.0.9;
*    Se utilizează update-uri periodice pentru a menține informația din tabelele de rutare corectă. Aceste update-uri sunt utilizate și în cazul în care un router nu mai funcționeaza în acest interval de 30 de secunde;
*    În momentul în care schimbăm topologia, folosim update-uri provocate pentru a propaga informația la noduri;
*    RIPv2 ne permite să realizăm autentificarea la nivel de interfață;
*    RIP realizează “routing by rumor” și este mult mai predispus la crearea buclelor față de celelate protocoale de rutare, deoarece acesta trimite întreaga sa tabelă la routerele adiacente. O dată primită aceasta tabelă, toate celelalte routere fac același lucru și, deoarece nu există o relație reală de vecin sau un calcul al rutelor, routerele au puține cunoștințe directe despre rețelele disponibile. La finalul acestui transfer, mesajul primit nu este identic cu cel inițial;
*   Datorită faptului ca acest protocol de rutare este de tip “distance vector” informația de rutare este determinată pe baza unui algoritm de tipul “shortest path”, spre exemplu algoritmul Bellman-Ford care determină calea optima de a ajunge la un nod distant ținând cont de câteva criterii de cost bine definite(numărul de hop-uri(noduri intermediare), lărgime bandă a conexiunii între 2 routere, etc.)

```
> Bellman- Ford funcționează prin supraestimarea lungimii căii de la vârful ales pentru pornire până la toate celelalte vârfuri, apoi relaxează în mod iterativ acele estimări prin găsirea a noi căi mai scurte decât cele estimate inițial.
```
 
*   Dezavantaj al protocoalelor de rutare: trimit update-urile folosind pachete IP deci există probleme de securitate. Un router poate să accepte update-uri invalide inițiate de la un atacator, un router care este incorect configurat sau echipamentul conectat la rețea, care rulează un protocol de rețea, fără stiința utilizatorului.
*   O soluție pentru această problemă este să se folosească autentificarea între routerele care trimit informații, asigurând astfel că routerele vor accepta numai pachetele trimise de surse care cunosc datele de autentificare. Această autentificare se realizează la nivel de interfață și nu va cripta tabela în momentul trimiterii
*   Configurarea autentificării in RIPv2 presupune crearea unui key chain cu nume si cu cel puțin o cheie(parola). Activarea are loc pe interfață. Un key-chain este un set de parole care sunt utilizate pentru autentificare. Pentru a nu întampina erori este necesar sa se folosească același set de parole pe interfețele asociate aceleiași legături. Parolele din key-chain sunt rotite periodic după o regulă cunoscută de ambele echipamente și pot fi transmise în clear-text sau folosind un hash md5.


# 1.3 Forma unui mesaj de tip RIPv2


![](https://selmanhaxhijaha.files.wordpress.com/2014/07/rip-formati.jpg)
 1. Command: indică tipul pachetului, cerere sau răspuns. Cererea presupune ca routerul să trimită întreg sau o parte din tabelul de rutare. Mesajele de răspuns conțin intrări de rută. Mesajul de răspuns este setat periodic sau ca răspuns la o solicitare;
1.  Version: specifică versiunea de RIP. Este 2 pentru RIPv2 si 1 pentru RIPv1;
1.   Address Family Identifier: specifică familia de adrese. RIP este conceput pentru a transporta informații de rutare pentru mai multe protocoale. Fiecare intrare are un identificator de familie de adresă pentru a indica tipul de adresa specificat. Identificatorul familiei de adrese pentru IP este            AFI este setat 0xFFF pentru prima intrare pentru a specifica faptul că restul intrării conține informații de autentificare;
1.   Route Tag este utilizat în scopul marcării rutelor care au fost importante(redistribuite) din alte protocoale de rutare. În momentul în care un router primește informații despre o rețea ca fiind importantă, acesta va conserva valoarea acestui câmp;
1.   IP adress: specifică adresa IP a destinației;
1.   Subnet Mask: conține informația de subrețea a destinației. Dacă acest câmp este 0 înseamnă ca nu a fost specificată nicio informație de subrețea la intrare;	
1.   Next-hop: indică adresa IP a următoarei rețele intermediare (hop) către care sunt trimise pachetele. Daca acest câmp e setat la 0.0.0.0 adresa de la care se trimite update-ul este cel mai bun next-hop;
1.   Metrica: indică câte routere intermediare au fost folosite pentru a ajunge la destinație. Această valoare este între 1 si 15 pentru o rută validă sau 16 pentru o rută neaccesibilă sau infinită;

# 1.4 Cum funcționează
*  După pornirea configurației nevolatile – memoria spune unui router care rulează protocolul RIP la ce rețea este conectat în mod direct. Ulterior această informație este încărcată in tabela sa de rutare;
*  Routerele direct accesibile vor primi update-ul, își vor actualiza tabelele de rutare și vor genera propriile update-uri (actualizări de rutare) care vor reflecta modificările corespunzătoare;
*  În cazul în care un update prezintă o valoare mai bună decât cea stocată în prezent în tabel, tabela de rutare trebuie actualizată cu această nouă informație. Această actualizare nu are grijă dacă expeditorul acesteia este, de asemenea, routerul care este în prezent selectat drept next-hop;
*  Dacă o actualizare de rutare oferă o valoare mai rea decât cea stocată în prezent în tabel, tabela de rutare trebuie actualizată cu această informație dacă expeditorul acesteia este next-hop pentru această rețea(adresa next-hop din tabela este identică cu adresa sursă a update-ului). Actualizările de rutare cu o metrică mai rea sunt relevante doar dacă cineva de la acel router este menționat în intrarea efectivă în tabel;
*  Mai pe scurt:
 * *  Fiecare router deține un director, care indică către alte rețele(intrările next-hop din tabelă) fără a cunoaște exact locația acestora;
* *   Datagramele urmează aceste “indicatoare” și în cele din urmă ating obiectivele lor;
* *   Informațiile despre aceste indicatoare se bazează pe actualizările de rutare.

# 1.5 Timere
* Update Timer:
> Valorea implicită: 30s.
> Timpul dintre update-urile periodice.
* Invalid Timer:
> Valoarea implicită: 180s.
> Specifică cât timp o rută din tabelul de rutare poate exista fără a fi actualizată.
> După ce expiră, metrica pentru ruta respectivă va fi setată pe 16( făcând destinația de neatins) și este activat hold-down timer.
* Flush Timer:
> Valorea implicită: 240s.
> După ce expiră, ruta va fi ștearsă din tabelul de rutare corespunzător.
* Hold-down Timer:
> Valoarea implicită: 180s.
> Când RIP primește informații despre o rută invalidă, este activat acest timer pentru ea.
> RIP începe să anunțe că ruta este invalidă.
> Cât timp este activ nu se pot face update-uri pentru ruta respectivă, deci permite stabilizarea ei.

# 1.6 Prevenirea buclelor

 * Split Horizon:
>    Nu luați în considerare rutele al căror Next Hop se potrivește cu interfața căreia îi trimit mesajul RIPv2
*  Route Poisoning:
>   Trimiterea unei rute cu metrica infinit atunci când traseul eșuează
*  Triggered Update:
>  Trimiterea imediată al unui update despre ruta respectivă atunci când informațiile de rutare se schimbă



