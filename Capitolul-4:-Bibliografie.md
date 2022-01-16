# Link-uri
* https://ro.wikipedia.org/wiki/RIP
* https://www.techrepublic.com/article/cisco-administration-101-know-the-basics-about-ripv2/
* https://networkencyclopedia.com/routing-information-protocol-rip/
* https://www.ict.tuwien.ac.at/lva/384.081/infobase/P40-RIP_v4-6.pdf
* http://ham.elcom.pub.ro/rs/platf/rs-lab2.pdf
* http://193.226.51.37/down/cisco/ccna2/C7.pdf
* http://calin.comm.pub.ro/Didactice/ARI/Notite%20curs/Prez/Ro/ARI_R_c4_Topol.pdf
* http://retele-de-calculatoare.weebly.com/21-topologia-retelelor.html
* https://www.scritub.com/stiinta/informatica/retele/Topologii-de-retea51637.php
* https://www.yumpu.com/ro/document/read/39837221/4-retele-de-calculatoare
* https://wiki.dcae.pub.ro/index.php/Socket-uri_de_re%C8%9Bea

# **_Cod_**
## 1. inspirat de la informațiile prezentate la https://pypi.org/project/netifaces/

> >   for interface in netifaces.interfaces():
> >       if interface != "lo" and interface != "enp0s3":
> >           addr = netifaces.ifaddresses(interface)
> >           ip = addr[netifaces.AF_INET][0]['addr']
> >           ip_interfaces.append(ip)
> >           netmask = addr[netifaces.AF_INET][0]['netmask']
> >           netmask_interfaces.append(netmask)

> lock = threading.Lock()
Scop: Interfața "enp0s3" reprezintă conexiunea la internet, iar "lo" este pentru loopback. Adresele IP pentru legăturile dintre routere le-am trecut pe restul interfețelor disponibile pe mașina virtuală(enp0s8, enps09, enp0s10). Prin intermediul bibliotecii netifaces determinăm adresele IP si masca de rețea pentru fiecare interfață de pe ruter. Adresele IP le salvăm în vectorul ip_interfaces deoarece vom avea nevoie de ele ulterior pentru a crea socket-urile UDP.

## 2. inspirat de la informațiile prezentate la https://stackoverflow.com/questions/5619685/conversion-from-ip-string-to-integer-and-backward-in-python

> *  def ip2int(addr):
> *      return struct.unpack("!I", socket.inet_aton(addr))[0]


> *  def int2ip(addr):
> *      return socket.inet_ntoa(struct.pack("!I", addr))

Scop: ne ajută la codificarea și decodificarea adreselor ip.

## 3.  inspirat de la informațiile prezentate la https://stackoverflow.com/questions/603852/how-do-you-udp-multicast-in-python

> *   for ip in ip_interfaces:

> *              # send
> *              sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM, socket.IPPROTO_UDP)
> *              sock.setsockopt(socket.IPPROTO_IP, socket.IP_MULTICAST_TTL, 20)

> *              # receive
> *              sock.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
> *              sock.bind((mcast_group, mcast_port))

> *              sock.setsockopt(socket.IPPROTO_IP, socket.IP_MULTICAST_IF, socket.inet_aton(ip))
> *              mreq = socket.inet_aton(mcast_group) + socket.inet_aton(ip)
> *              sock.setsockopt(socket.IPPROTO_IP, socket.IP_ADD_MEMBERSHIP, mreq)

> *              self.mcast_sock_list.append(sock)

Scop: crearea socket-urilor UDP pe interfețele de pe ruter.
