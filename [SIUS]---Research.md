# Porównanie możliwych operacji do wykonania z poziomu dockera i libvirta

## Operacja:	
Docker vs Libvirt

### Pobieranie bazy do stworzenia maszyny	
Docker:Docker Hub template	
Libvirt:ISO wystawiane libvirtowi z aplikacji / lokalny dysk hypervisora

### Tworzenie maszyny na podstawie opisu	
Docker:Dockerfile	
Libvirt:XML

### Dostęp do maszyny	
Docker:Polecenia podawane przy starcie kontenera	
Libvirt:Adres VNC

### Start/Stop	
Docker:Start from image/stop	
Libvirt:Create Destroy domain

### Wykonanie polecenia w maszynie	
Docker:Uruchomienie z parametrem	
Libvirt:Ręcznie, przez VNC

### Instalacja Systemu	
Docker:gotowy system pobrany z dockerhuba	
Libvirt:Poprzez VNC

### Hypervisor	
Docker:Nie jest konieczna znajomość sprzętu	
Libvirt:Konieczne są informacje o maszynie hypervisora