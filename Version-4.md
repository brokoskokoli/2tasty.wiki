# Concept Collaborative

Page with javascript links that are loading the search resultats from the servers asyncron.
Mini server proxy to prevent privacy of other servers and the bann servers. 

General handling: 
* allow download -> download recipe and add it to local database
* Direct link to content on other server to like etc

Es fehlen noch konzepte dazu, wie das mit der authentifizierung klappen soll... 
Std ist, dass der Server einfach nur das rezept anfragt und der das dann über einen Link immer wieder ausliefert. 

zentralisiert:
Ein Server bekommt eine unique id bei der anmeldung am proxyserver.
Danach wird er nur noch unter der geführt. Es gibt eine öffentliche und eine private, die nur zwischen dem server und dem proxyserver benutzt wird. 

Benutzer: bitte um id -> server schickt email an die mailadresse mit link an lokale cloud die dann den code wieder an den zentralserver schickt mit der email, der die dann bestätigt. User bekommt einen privaten und einen öffntlichen code zugewiesen und kann mit dem privaten code bewerten und dinge ändern und mit dem öffentlichen können andere user den einsehen. Damit wird dann die identität vom user von dem server losgelöst wobei ein user immer auf einem server abgelegt ist. Mit der privaten id kann man die rezepte auf neuem server ablegen (export/import). 

Daten allgemein: Anfrage immer über den server
* lokaler proxy um aufrufe zu sparen
* flag im entfernten rezept ob synchron auf proxyserver -> proxyserver wird bei jedem aufruf kontaktiert und liefert einen status ob noch aktuell ist zurück (versionsnummer)
