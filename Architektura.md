Wysokopoziomowa architektura rozwiązania:
<br><br>

![deployment](https://raw.githubusercontent.com/liscju/backuprepo/master/dockermanagerdeployment.png)

<br><br>
DockerManager do działania potrzebuje uruchomionej instancji Dockera , w obecnej wersji korzysta także z bazy tworzonej w pamięci dla łątwiejszej deweloperki.
<br><br>
Diagram klas:
<br><br>

Kontener:
<br><br>
![Kontener Diagram Klas](https://github.com/liscju/backuprepo/blob/master/ContainerControllerDiagramKlas.png?raw=true)
<br><br>
Klasa ContenerController zarządza kontenerami dockerowymi. Sprawdza on jakie kontenery są w danym momencie odpalone, jaki jest ich stan. Przy jego pomocy można przeglądać ich stan, kończyć ich działanie.

<br><br>
Obrazy
<br><br>
![ImageControllerDiagramKlas](https://github.com/liscju/backuprepo/blob/master/ImageControllerDiagramKlas.png?raw=true)
<br><br>
Klasa ImageController zarządza obrazami dockerowymi. Odczytuje jakie obrazy zostały wgrane na danym kontenerze, umożliwia także wgrywanie nowych. Nowe obrazy można tworzyć w oparciu o dockerfile, na podstawie nazwy obrazu. Z jego poziomu można uruchomić dany obraz, a także uruchomić krótkie polecenie konsolowe z odczytaniem jego wyjścia.
<br><br>
Login
<br><br>
![LoginControllerDiagramKlas](https://github.com/liscju/backuprepo/blob/master/LoginController.png?raw=true)
<br><br>
LoginController odpowiada za logowanie i rejestrację użytkowników przy pomocy SpringSecurity. 
<br><br>

Home
<br><br>
![HomeControllerDiagramKlas](https://github.com/liscju/backuprepo/blob/master/HomeController.png?raw=true)
<br><br>
HomeController odpowiada za wyświetlenie statycznych stron pomocniczych aplikacji.
<br><br>
