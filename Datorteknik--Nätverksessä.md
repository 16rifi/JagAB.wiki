### **Förklaring och motivering**
Detta är en essä som jag skrev i ämnet datorteknik i årskurs 1. Beskriver vad de olika lagren i nätverkssystemet OSI TCP/IP gör och hur de fungerar. Dessutom står det lite om varför trådlösa nätverk oftast är långsammare än trådbundna.
Jag har med denna essä för att visa på mina kunskaper inom datorteknik.


# **Arbete**

OSI-modellen:
![bild på osi modellen](https://media.discordapp.net/attachments/441198860061245452/488741607726907403/unknown.png)
OSI

Physical layer:
Det fysiska lagret ansvarar för det mest elementära hårdvaran i ett datornätverk. Lagret stöder det elektriska eller mekaniska gränssnittet till det fysiska mediet. Det innehåller bland annat kablar och nätverkshubbar.Det fysiska lagret är det enda lager som arbetar med fysiska mediet direkt (genom trådlös eller kabel) Det fysiska lagret är det enda lagret som man kan röra fysiskt, genom att röra kablarna.
Exempel på protokoll:
IEEE 802 delar upp datalänkslagret i underlag, nämligen de logiska länkstyrningama LLC och MAC -lagren, vilka tillhandahåller protokollmultiplexering respektive en multiplaccessmekanism.
IEEE 802 består av standarder med separata arbetsgrupper som reglerar olika kommunikationsnätverk, inklusive IEEE 802.1, 802.3, 802.11 och 802.15.

Data link layer:
Data link-lagret får uppdrag av nätverkslagret som ligger ovanför. För att göra uppdragen använder det sig av det fysiska lagret. Datalink-lagret ansvarar för dataöverföring mellan två noder i ett Wide Area Network (WAN) och överföring av data inom ett nätverkssegment i ett Local Area Network (LAN)
Lagret innehåller två sublayers som skrivs i IEEE.802 LAN standarderna Media Access Control (MAC) och Logical Link Control (LLC)

MAC: MAC-lagret styr nätverksnodernas åtkomst till det fysiska lagret. Varje dator har sin egen unika MAC-adress. Ett exempel på ett protokoll som ligger i Media Access Control-lagret är Ethernet. MAC-adressen är 48 bitar lång och skrivs oftast i en sekvens med 12 hexadecimala siffror. Ett exempel på hur en MAC-adress kan se ut är: 00-0C-29-9C-B3-33
De sex första hexadecimala siffrorna i adressen motsvarar en tillverkares unika identifierare, medan de sista sex siffrorna motsvarar enhetens serienummer.
MAC-adressen kan ibland också kallas för Fysisk adress.

LLC: LLC-lagret handlar om att hantera trafik (flödes- och felkontroll) över det fysiska mediet. LLC-lagret kan också tilldela sekvensnummer till ramar och spåra bekräftelser.
Broadcast: Broadcast innebär att man skickar ett paket som tas emot av alla enheter på nätverket istället för endast en, som skulle hända vid en enkelsändning. Broadcast används mest i lokala nätverk då det inte skulle gå att skicka till alla på hela internet.
På grund av broadcastens “shotgun-liknande” sätt att distribuera data börjar man allt mer att byta ut det mot flersändning istället och IPv6 stödjer inte broadcast alls.
Både Ethernet och IPv4 använder sig av adresser bestående av bara ettor för att indikera ett paket som ska broadcastas.

Network layer:
Nätverkslagret översätter logiska namn och adresser till fysiska adresser. Det adresserar meddelanden och avgör vilken väg meddelandet ska färdas. Nätverkslagret levererar paket från sändare till mottagare. Nätverkslagret hanterar dessutom trafikproblem, såsom stockningar.
Nätverkslagret känner till adressen till de närliggande noderna i nätverket, paketerar output med korrekt nätverksadressinformation, väljer rutter och servicekvalitet och känner igen och vidarebefodrar inkommande meddelanden till transportlagret för lokala värddomäner.

Huvuduppgiften som nätverkslagret har är att ta hand om möjligheten att skicka information till och från alla värdar i ett givet nätverk eller internet. Nätverkslagret måste lösa några problem, dessa kan vara att se om nätverket är uppkopplingsfritt eller uppkopplingsbaserat, alltså om man mottagaren behöver bidra med något i processen eller inte.
IP-adress är det nummer som identifierar datorn (eller någon annan enhet) när man använder internet. Den första delen i adressen visar vilket nätverk som datorn är kopplat till. Eftersom att IP inte använder domännamnen på en dator måste det omvandlas till en IP-adress istället.

En IP-adress är uppdelad i 4 bytes och varje byte är 8 bitar. En bit är antingen en etta eller nolla i binär form.
En nätverksadress är en identifierare för ett nod eller nätverksgränssnitt i ett telekommunikationsnät.
Nätverksadresser är ofta utformade för att vara unika i hela nätverket, även om vissa nätverk tillåter lokala eller privata adresser som kanske inte är unika.
Mer än en typ av nätverksadress kan användas i ett nätverk.
En broadcastadress är en logisk adress där alla enheter anslutna till ett kommunikationsnät med flera åtkomst är aktiverade för att ta emot data. Ett meddelande som skickas till en sändningsadress mottages typiskt av alla nätverksanslutna värdar, snarare än av en specifik värd. I IPv4-nätverk är broadcastadresser speciella värden i värdidentifieringsdelen av en IP-adress.

Om man ska dela upp IP:n 172.17.5.1 till 2500 datorer behöver man göra så att det är en Klass B, alltså att Subnetmasken är över 255.255.0.0 och under 255.255.255.0 då det gör att IP:n har 65534 möjliga användare, det blir så här många i överskott eftersom att klassen under bara kan ha 254 användare.
Ska man dela upp IP:n 192.168.1.1 till 25 datorer så använder man klass C dvs mellan subnetmaskerna 255.255.255.0 och 255.255.255.255.

Exempel på protokoll:
IP (Internet Protocol) har till uppgift att leverera paket från källvärden till destinationsvärdenendast baserat på IP-adresserna i pakethuvudena. I detta syfte definierar IP paketstrukturer som inkapslar data som ska levereras. Det definierar också adresseringsmetoder som används för att märka datagrammet med källa och destinationsinformation.
Den största versionen av IP är IPv4 och dess efterträdare är IPv6
Ett problem med IPv4 är att man bara kan ha 4,3 miljarder olika IP-adresser (eftersom att adresserna är 32 bitar långa) vilket inte är tillräckligt, vilket har gjort att bl.a företag delar upp adresser i flera olika adresser för att inte använda lika många.
IPv6 har inte detta problem då man har väldigt många fler adresser som är möjliga, teoretiskt 3,4·1038 adresser (eftersom att det har 128 bitars adresser)

Transport layer:
Transportlagret ser till att informationen som skickas mellan värdar kommer fram intakt.
Anledningen till att man har transportlagret är så att det är pålitligt och säkert att skicka data mellan olika värddatorer.
Lagret arbetar med lagren över för att leverera och ta in data utan fel. Applikationsmeddelanden delas upp i segments av send-sidan och skickas till nätverkslagret. Segmenten sätts ihop igen till meddelanden och skickar dem till applikationslagret.
Exempel på protokoll:
TCP (Transmisson Control Protocol) är ett av huvudprotokollen i TCP/IP.
TCP tillhandahåller pålitlig, beställd och felkontrollerad leverans av en ström av oktetter mellan program som körs på värdar som kommunicerar via ett IP-nätverk. Större Internet-applikationer som World Wide Web, email, fjärradministration och filöverföring är beroende av TCP. Program som inte kräver pålitlig dataströmtjänst kan använda UDP (User Datagram Protocol), som tillhandahåller en anslutningsfri datagramtjänst som understryker minskad latens över tillförlitlighet.

Session layer:
Lagret ansvarar för att hantera och skapa sessioner som exempelvis filöverföring. En sessionsförbindelse skapas med tjänster som kommer från lagret innan, transportlagret.
Sessionslagret jobbar bland annat med att starta, upprätthålla och synka dialog mellan enheter som t.ex telnet, ssh och ftp och ansvarar för eventuell återstart efter avbrott.
En koppling mellan två noder kan vara tillräckligt lång för att skicka ett meddelande i en riktning men kan andra sessioner kan vara längre så att båda noderna kan skicka till varandra flera gånger. För de applikationer som använder internet har varje session en port. En port är ett nummer som är kopplat till en applikation på övre lager. HTTP (Hypertext Transfer Protocol) är ett program som alltid har portnummer 80, däremot kan de flesta andra postnumren användas till andra applikationer.
Exempel på protokoll:
NetBIOS (Network Basic Input/Output System) låter applikationer kommunicera från separata datorer över ett LAN (Local Area Network)
Man kan med netBIOS kontakta värdnamn över ett lokalt nätverk istället för IP:n. Ett exempel kan vara “ping dator2” istället för “ping 192.168.0.10”.

Presentation layer:
Presentationslagret fungerar som data-översättare i nätverket.
De tjänster som utförs i presentationslagret är komprimering, kryptering, bitordning, byteordning och filformat.
Presentationslagret säkerställer att kommunikationen som passerar genom är i lämplig form för mottagaren. Exempelvis kan ett presentationslager-program formatera en filöverföringsförfrågan i binär kod för att säkerställa en lyckad filöverföring.
Program i presentationslagret adresserar tre aspekter av presentation:
• Dataformat - till exempel ASCII eller binära format
• Kompatibilitet med värdens operativsystem
• Inkapsling av data till meddelanden för överföring via nätverket
Ett exempel på ett program som går igenom detta lager är det som tar hand om webbens HTTP. Det skickar förfrågningar från användaren till webbservern/läsaren någon annanstans i nätverket. Det meddelande som kommer tillbaka inkluderar en MIME(Multi-Purpose Internet Mail Extensions) header som visar vad det är för någon sorts fil så att rätt verktyg kan användas för att presentera den för användaren.
På detta sätt kan allt skickas i samma format ända tills att användaren ska se filen.
Exempel på protokoll:
Telnet är ett protokoll som är menat för textbaserad inloggning på datorer. Det används dock också för kommunikation mellan t.ex processer som är automatiserade. Majoriteten av applikationsprotokoll på Internet använder kommandon som är textbaserade vilket gör att Telnet kan användas i kommunicering med många olika servrar.

Application layer:
Allting som händer i applikationslagret skrivs i klartext istället för i t.ex binär kod.
Applikationslagret är det lager som ansvarar för att visa information för användaren och är på så sätt det lager man använder direkt när man sitter vid datorn.
Exempel på protokoll:
Hypertext Transfer Protocol (HTTP) är det protokoll som används för att överföra webbsidor på informationsnätverket World Wide Web, även förkortat till WWW på Internet. Från början var syftet med HTTP att tillhandahålla en metod för att överföra HTML-sidor från Webbservrar till klienter.
Simple Mail Transfer Protocol (SMTP) är det protokoll som används vanligast för att skicka email. SMTP går via TCP oftast genom port 25 och på senare dagar har port 587 börjat användas.


TCP/IP:

Link layer:
Länklagret är det lägsta lagret i TCP / IP-modellen; Det hänvisas också till i vissa texter som nätverksgränssnittlagret. Länkskiktet kombinerar de fysiska och datalänkslagsfunktionerna i ett enda lager. Detta inkluderar ram fysiska nätverksfunktioner som modulering, linjekodning och bitsynkronisering, ramsynkronisering och feldetektering och LLC och MAC-sublayerfunktioner. Vanliga protokoll innefattarARP, NDP, IEEE 802.3 och IEEE 802.11.

Internet layer:
Associeras med nätverkslagret i OSI-modellen och det jobbar med bland annat trafikkontroll, logisk adressering och fragmentering. Exempel på Protokoll: IP

Transport layer:
Fungerar på samma sätt som transportlagret i OSI-modellen och protokoll innehåller TCP och UDP.

Application layer:
Relaterade till OSI-modellens session, presentations- och applikationslager. Applikationsskiktet i TCP / IP-modellen används för att hantera alla process-till-process-kommunikationsfunktioner; Dessa funktioner utförs av flera olika lager vid hänvisning till OSI-modellen. Det finns ett antal olika funktioner som utförs av detta lager, inklusive sessionunderhåll och uppsägning, översättningar av teckenkod, datakonvertering, komprimering och kryptering, fjärråtkomst, nätverkshantering och elektroniska meddelanden för att nämna några. Vanliga protokoll innefattar NetBIOS, MIME, TLS, SSL, FTP, DNS, HTTP, SMTP och många andra

Trådlöst nätverk:
Trådlöst nätverk gör att man inte behöver ha kablar från de enheter som använder nätverket. När datorn skickar något till nätverket så behöver det skicka lika mycket information för att kontrollera att den riktiga informationen faktiskt kom fram, vilket gör att inte lika mycket kan skickas samtidigt. Det här är anledningen till att man nästan alltid har en ethernet-kabel när man spelar så kopplingen måste vara så snabb som möjligt. Med kabel behöver inte datorn skicka lika mycket kontrollinformation. 

Internets historia:
Internet började som ett projekt i universitetsvärlden i USA och meningen med forskningen var att kunna ansluta datorer över långa avstånd till varandra. J.C.R. Licklider kom på idén att ha ett nätverk som går över hela världen under 1960-talet.
Licklider blev chef för Defence Advanced Research Projects Agency (DARPA) vilket var ett forskningsprojekt där han fick resurserna för att utveckla sina idéer. Det här var någonting som det amerikanska försvaret också hade tankar kring då långdistanskommunikation kanske inte skulle klara sig speciellt bra om det blev krig.
De ville göra ett nätverk som gjorde att paketen kunde ta flera vägar för att ta sig fram och att tekniken skulle göra så att allt kom fram. Under den tiden kunde telenäten störas lätt, exempelvis då en kabel klipps så skulle förbindelsen försvinna helt.
ARPANET var det första nätet som byggdes och det var ett paketförmedlat nät som internet idag är fast det var rejält mycket mindre än internet är. E-mail blev tidigt populärt då det utvecklades tidigt för ARPANET.
Nät ARPANET blev större anslöt sig fler och fler och försvaret som tidigare tänkt använda nätet för militären övergav det för att det blev för stort att kontrollera och skapade istället sitt eget nät, MILNET.

Metod:
För att skriva essän har jag sökt efter information på nätet och tagit information från ungefär tre källor per lager så att man kan få informationen i lite olika ord för att det ska bli lättare att förstå. Sen har jag skrivit lager för lager i ordning med fysiska först och applikation sist.

Slutsats:
Det som har varit intressant med det här arbetet är att man får se hur nätverk är uppbyggda lager för lager så att man kan se vad som händer mellan kabeln och det man ser på skärmen. Däremot har det varit ganska långtråkigt att leta upp information och förstå vad det är som händer i varje lager då det är väldigt mycket rå fakta. Jag har svårt att tro att jag skulle vilja jobba med nätverk i framtiden som det ser ut nu, men min åsikt kan ändras om man får se allt på riktigt istället för att läsa om det på internet. Om jag skulle välja ett område skulle det vara Applikationslagret så man nog kan se frukten av sitt arbete lättare.

Källor:

http://www.tcpipguide.com/free/diagrams/tcpiplayers.png
https://en.wikipedia.org/wiki/Network_address 
http://www.rejas.se/fritis/datorkommunikation/chap_internetteknik.html#AEN913 
https://sv.wikipedia.org/wiki/Fysiskt_skikt 
http://searchnetworking.techtarget.com/definition/physical-layer 
https://en.wikipedia.org/wiki/Transmission_Control_Protocol 
http://searchnetworking.techtarget.com/definition/Data-Link-layer 
https://www.lifewire.com/media-access-control-mac-817973 
https://en.wikipedia.org/wiki/Internet_Protocol 
http://searchnetworking.techtarget.com/definition/Media-Access-Control-layer 
https://sv.wikipedia.org/wiki/Broadcast_(datorn%C3%A4tverk) 
https://sv.wikipedia.org/wiki/N%C3%A4tverksskikt 
http://searchnetworking.techtarget.com/definition/Network-layer 
https://sv.wikipedia.org/wiki/Transportskikt 
https://sv.wikipedia.org/wiki/Hypertext_Transfer_Protocol
http://searchnetworking.techtarget.com/definition/Transport-layer 
https://en.wikipedia.org/wiki/Broadcast_address 
https://www.techopedia.com/definition/9760/transport-layer 
https://sv.wikipedia.org/wiki/Sessionsskikt 
http://searchnetworking.techtarget.com/definition/Session-layer 
http://searchnetworking.techtarget.com/definition/presentation-layer
https://sv.wikipedia.org/wiki/Presentationsskikt
https://en.wikipedia.org/wiki/NetBIOS
https://en.wikipedia.org/wiki/Presentation_layer
https://www.techopedia.com/definition/8955/presentation-layer
https://en.wikipedia.org/wiki/Application_layer
https://sv.wikipedia.org/wiki/Applikationsskikt
https://sv.wikipedia.org/wiki/Simple_Mail_Transfer_Protocol
https://en.wikipedia.org/wiki/Telnet 
https://www.techopedia.com/definition/19935/ieee-802
http://www.pearsonitcertification.com/articles/article.aspx?p=1804869 
https://sv.wikipedia.org/wiki/IP-adress 
http://itlararen.se/videos/network/network15.html 
http://www.rejas.se/fritis/datorkommunikation/chap_internet.html 
