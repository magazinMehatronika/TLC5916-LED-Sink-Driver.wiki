Kaskadna veza
Prilikom pisanja programa pazilo se na modularnost i lakoću korišćenja u budućnosti, pa su posebno napisane funkcije, koje se u glavnom (main.c) programu pozivaju prilikom podešavanja. MSP430FR2311 nakon toga ulazi u sleep mod u kome je potrošnja minimalizovana iz koga se pritiskom na dugme, interaptom na portu 2.0 vrši ponovno setovanje intenziteta sijanja LED kanala TLC5916.

Funkcija setToSpecialMode()
U ovoj fukciji TLC5916 prelazi u specijalni mod u kome može izvršiti dve komande. Jedna je za podešavanje intenziteta sijanja LED kanala, koja se kodira po originalnom datašitu (http://www.ti.com/lit/gpn/TLC5916) – writeConfigurationCode(code).

Druga je za čitanje eventualne greške prilikom rada readErrorStatusCode().

Funkcija setToNormalMode()
Ova funkcija prebacuje TLC5916 u normalni režim rada u kome se pozivanjem funckije setLED(code) kontroliše koji od 8 kanala je upaljen, a koji ugašen.

Funkcija setLED(buffer, duration)
Funkcija ima dva parametra. Prvi je sam kod u vidu binarnog osmobitnog broja u kome setovani bit uključuje dati LED kanal. Duration je vrednost koja ukazuje koliko taktova će funkcija „zakočiti“ izvršavanje programa, kako bi se u nekim aplikacijama podesilo trajanje sijanja LED izlaza.

Interapt rutina je pisana za port 2.0, i to kao najjednostaviji pull-up hendler za pritisak na prekidač postavljen na tom portu. Napisana je u osnovnoj verziji samo radi demonstracije u ovom primeru. Bolje bi bilo da se switch komanda nalazi u main() delu, a ne u interapt hendleru, ali u ovom primeru to nema neki uticaj na samo izvršavanje.