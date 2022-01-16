# 3.1 Creare Topologie
Vom utiliza socket-uri UDP. 
## Protocolul UDP
> Protocolul UDP este un serviciu neorientat conexiune: nu se stabilește o conexiune între client și server. În acest sens, serverul nu așteaptă apeluri de conexiune, ci așteaptă direct datagrame de la clienți. Nu se garantează ordinea primirii mesajelor și nici prevenirea pierderilor pachetelor. 
> Mesajele, așa numitele datagrame, sunt trimise către alte gazde dintr-o rețea IP fără a fi nevoie de a configura în prealabil canale speciale de transmisie sau căi de date. Socket-ul UDP trebuie doar deschis pentru comunicare. Ascultă mesajele primite și trimite mesaje la cerere.

În implementarea de față, fiecare interfață de pe ruter va fi un socket UDP. 


# 3.2 Verificare funcționalitate

![](https://i.postimg.cc/zBGLfdCj/Captur-de-ecran-2022-01-16-140620.jpg)
Utilizând VirtualBox:
 Pornind de la o mașină virtuala de bază, am creat 6 clone, fiecare reprezentând un ruter.
 Pe fiecare ruter astfel creat am setat adresele IP pentru fiecare interfață. Verificăm conectivitatea dintre mașinile virtuale rulând comanda ping <adresa IP către care dorim să trimitem pachete>.
 În acest moment se rulează aplicația creată pentru descoperirea topologiei pe toate cele 6 mașini virtuale. 
 Instanțele aplicației vor schimba date și vor descoperi topologia în maniera descrisă de RIPv2. 
