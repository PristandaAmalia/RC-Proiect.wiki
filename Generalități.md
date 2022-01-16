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
*   Dezavantaj al protocoalelor de rutare: trimit update-urile folosind pachete IP deci există probleme de securitate. Un router poate să accepte update-uri invalide inițiate de la un atacator, un router care este incorect configurat sau echipamentul conectat la rețea, care rulează un protocol de rețea, fără stiința utilizatorului.
*   O soluție pentru această problemă este să se folosească autentificarea între routerele care trimit informații, asigurând astfel că routerele vor accepta numai pachetele trimise de surse care cunosc datele de autentificare. Această autentificare se realizează la nivel de interfață și nu va cripta tabela în momentul trimiterii
*   Configurarea autentificării in RIPv2 presupune crearea unui key chain cu nume si cu cel puțin o cheie(parola). Activarea are loc pe interfață. Un key-chain este un set de parole care sunt utilizate pentru autentificare. Pentru a nu întampina erori este necesar sa se folosească același set de parole pe interfețele asociate aceleiași legături. Parolele din key-chain sunt rotite periodic după o regulă cunoscută de ambele echipamente și pot fi transmise în clear-text sau folosind un hash md5.


# 1.3 Forma unui mesaj de tip RIPv2


![](https://www.linkpicture.com/view.php?img=LPic61e3f7f9974481412031966)