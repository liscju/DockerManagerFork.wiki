# Dokumentacja techniczna

W ninejszym opracowaniu zostanie przedstawiona wysokopoziomowa architektura systemu

## Diagram Klas

![class_diagram_libvirt](https://cloud.githubusercontent.com/assets/6627878/8248257/0bd9d7de-165d-11e5-9193-54aa30aff51f.png)

### LibvirtController

Klasa odpowiedzialna za przyjmowanie żądań od klienta w postaci zapytań HTTP i zwracająca strony zawierające wynik. Aby wykonać odpowiednie akcję na serwerze komunikuje się z klasą LibvirtServerDAO.

### LibvirtServerDAO

Klasa pośredniczy pomiędzy LibvirtControllerem i LibVirtConnector. Zajmuje się ona konwersją parametru pomiędzy nimi z wewnętrznych modeli Libvirta na modele aplikacji.

### LibvirtConnector

Klasa odpowiada za komunikację z serwerem Libvirt. Jest ona odpowiedzialna za wysyłanie zapytań do serwera i odczyt ich wyników. 

### DomainXMLBuilder

Klasa odpowiedzialna za tworzenie plików xml na podstawie podanych danych. Są one przekazywane w trakcie komunikacji z libvirt który na ich podstawie jest w stanie stworzyć maszynę wirtualną.

