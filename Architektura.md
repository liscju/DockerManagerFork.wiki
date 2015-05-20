Wysokopoziomowa architektura rozwiązania:

![deployment](https://raw.githubusercontent.com/liscju/backuprepo/master/dockermanagerdeployment.png)

DockerManager do działania potrzebuje uruchomionej instancji Dockera , w obecnej wersji korzysta także z bazy tworzonej w pamięci dla łątwiejszej deweloperki.

Diagram klas:


Kontener:
![Kontener Diagram Klas](https://github.com/liscju/backuprepo/blob/master/ContainerControllerDiagramKlas.png?raw=true)

Klasa ContenerController zarządza kontenerami dockerowymi. Sprawdza on jakie kontenery są w danym momencie odpalone, jaki jest ich stan. Przy jego pomocy można przeglądać ich stan, kończyć ich działanie.


Obrazy
![ImageControllerDiagramKlas](https://github.com/liscju/backuprepo/blob/master/ImageControllerDiagramKlas.png?raw=true)

Klasa ImageController zarządza obrazami dockerowymi. Odczytuje jakie obrazy zostały wgrane na danym kontenerze, umożliwia także wgrywanie nowych. Nowe obrazy można tworzyć w oparciu o dockerfile, na podstawie nazwy obrazu. Z jego poziomu można uruchomić dany obraz, a także uruchomić krótkie polecenie konsolowe z odczytaniem jego wyjścia.


Login
![LoginControllerDiagramKlas](https://github.com/liscju/backuprepo/blob/master/LoginController.png?raw=true)

LoginController odpowiada za logowanie i rejestrację użytkowników przy pomocy SpringSecurity. 


Home
![HomeControllerDiagramKlas](https://github.com/liscju/backuprepo/blob/master/HomeController.png?raw=true)

HomeController odpowiada za wyświetlenie statycznych stron pomocniczych aplikacji.

