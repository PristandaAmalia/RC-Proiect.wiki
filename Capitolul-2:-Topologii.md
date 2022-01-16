#  2.1 Importanta topologiilor
Prin topologia unei rețele se înțelege modul de interconectare a calculatoarelor în rețea. Folosirea unei anumite topologii are influență asupra vitezei de transmitere a datelor, a costului de interconectare și a fiabilității rețelei.

# 2.2 Tipuri de topologii

![](https://i2.wp.com/systemzone.net/wp-content/uploads/2017/09/network-topology.png?w=600&ssl=1)

## 2.2.1 Topologia punct la punct ( point-to-point)
> cea mai simplă topologie, dar şi cu redundanţă minimă (redundanţa = 0, nu există nicio legătură de rezervă) → fiabilitate scazută.

## 2.2.2 Topologia magistrală (bus)
> *  se mai numește și magistrala liniară, deoarece există un singur cablu care leagă toate calculatoarele din rețea
> *  circulația pachetelor se face în ambele sensuri, fiecare calculator putând să transmită și să recepționeze
> *  cea mai folosită atunci când se realizează rețele locale de mici dimensiuni, iar performanțele nu trebuie să fie spectaculoase

## 2.2.3 Topologia inel (ring)
> *  conectează calculatoarele printr-un cablu în formă de buclă (nu există capete libere)
> *  defectarea unui calculator afectează întreaga rețea
> *  este o topologie activă în care calculatoarele regenerează semnalul și transferă datele în rețea, fiecare calculator funcționează ca un repetor, amplificând semnalul și transmițându-l mai departe; iar dacă îi este destinat îl copiază
> *  mesajul transmis de către calculatorul sursă este retras din bucla de către același calculator atunci când îi va reveni după parcurgerea buclei
> *  transmiterea datelor se face prin metoda jetonului (token passing). Cea mai cunoscută topologie inel este Token - ring de la IBM
> *  Token ring constă în controlul accesului la rețea prin pasarea unui jeton digital secvential de la o stație la alta. Când o stație primește accesul (jetonul), poate trimite date în rețea. Dacă stația nu are date de transmis, pasează mai departe jetonul următoarei stații și procesul se repetă

## 2.2.4 Topologia stea (star)
 > * folosește un calculator central care va fi conectat cu toate celelalte calculatoare prin cabluri directe
> *  toate transferurile de date se realizează prin intermediul calculatorului central
> *  dacă se folosește un calculator central de mare putere, atunci rețeaua va avea performanțe ridicate, însă defectarea acestuia duce la oprirea rețelei

## 2.2.5 Topologia mesh 
 > * cea mai complicată topologie, cu redundanţă maxima (există o legătură a unui nod cu toate celelalte noduri din reţea)→cel puţin 2 căi între oricare două noduri
> *  costul este ridicat(echipamente și cabluri)
> *  avantaj : număr mare de conexiuni -> fiabilitate ridicată

## 2.2.6 Topologii mixte 
 > * topologiile menţionate mai sus pot fi la rândul lor combinate şi rezultă sisteme deosebit de complexe aşa cum este cazul reţelei Internet (WAN), care este “o reţea de reţele”
> *  exemplu de reţea mixtă = topologia arbore (Tree), combină caracteristicile topologiilor punct-la-punct şi stea



