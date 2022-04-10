TKC5916 pretvara serijsku komandu preko sdi protokola u paralelnu komadu kojom se upravlja svakim od 8 LED kanala. Struje po kanalu su iste i nije moguće menjati intenzitet svake od struja, već se to radi za sve kanale odjednom. Moguće je samo svaki kanal paliti i gasiti.

```
//  MSP430FR2311 komunikacija sa Ti TLC5961  LED 8 kanalni sink drajver
//  konstante struje 3mA do 120 mA po kanalu
//  Dva radna moda: normalni i specijalni (detekcija greške i promena intenziteta struje diode)
//  Implementirane funkcije:
//  setLED (buffer, duration)
//                   - buffer: 0b******** - pozicija bita pali jedan od 8 kanala
//                   - duration: dužina trajanja sijanja LED kanala
//  SetToNormalMode ()
//                   - uvodi TLC5961 u normalni mod rada
//  SetToSpecialMode ()
//                   - uvodi TLC5961 u specijalni mod rada
//  writeConfigurationCode (code)
//                   - code: 0b******** -  CM|HC|CCO...CC7
//                   - značenje koda definisano u TLC5916 Datasheetu
//  readErrorStatusCode (code)
//                   - code: ox**
//                   - značenje koda definisano u TLC5916 Datasheetu
//
//  MSP430FR2311 - use sdi communication with TLC5916 LED Sink Driver
//  2 working modes: Normal and Special( Error Detection and Current Gain)
//
//                  MSP430FR2311
//                -----------------
//            /|\|                 |
//             | |                 |
//             --|RST         |
//               |             P1.0|-> ~OE(ED2)
//               |             P1.1|-> LE(ED1)
//               |             P1.5|-> CLK
//               |             P1.7|-> SDI
//    BTN->|P2.1      P2.0|<- SDO
//
// OPIS: Klikom na prekidač BTN, MSP izlazi iz sleep moda i
//           interapt rutinom menja intenzitet sijanja LED dioda
//
```

Upravljanje rada ovog kola vrši se uz pomoć TI MSP430FR2311 mikrokontrolera, koji je u ovoj aplikaciji korišćen u vidu TI LaunchPad razvojnog sistema MSP-EXP430FR2311. Šema povezivanja je krajnje jednostavna i data je ispod. Treba samo primetiti da je na izlazu R-EXT postavljen otpornik od 720 oma. Napon VLED može biti onaj koji je potreban za nesmetano sijanje LED kanala, sa jednom ili više redno vezanih dioda u svakom od njih. Treba samo paziti da ukupna struja po kanalu ne prelazi 120mA. Tu treba paziti i prilikom odabira otpornika na R-EXT izlazu kako se ne bi prekoračila maksimalna snaga.

![Standardno povezivanje MSP i TLC](https://user-images.githubusercontent.com/63721607/162624056-42e99335-5626-4c7c-adcf-ea035b181862.png)

Kolo TLC5916/7 ima u sebi ugrađen senzor temperature na svakom od kanala, koji u slučaju prekoračenja temperature od 120C gasi dati kanal dok se on ne ohladi. Nakon toga ga automatski pali. Posebnom funkcijom readErrorStatusCode(), koja je takođe ovde data može se pročitati koji od kanala je u nedozvoljenom režimu. Signalizacija stanja je ostavljena za neki drgi ilustrativni projekat. Programiranje je urađeno u TI Code Composer Studio V10.0 u C-u, bez upotrebe DriverLiba. 

Kaskadna veza Prilikom pisanja programa pazilo se na modularnost i lakoću korišćenja u budućnosti, pa su posebno napisane funkcije, koje se u glavnom (main.c) programu pozivaju prilikom podešavanja. MSP430FR2311 nakon toga ulazi u sleep mod u kome je potrošnja minimalizovana iz koga se pritiskom na dugme, interaptom na portu 2.0 vrši ponovno setovanje intenziteta sijanja LED kanala TLC5916.

![Kaskadna veza](https://www.magazinmehatronika.com/wp-content/uploads/2022/04/kaskadna-veza.jpg)

Interapt rutina je pisana za port 2.0, i to kao najjednostaviji pull-up hendler za pritisak na prekidač postavljen na tom portu. Napisana je u osnovnoj verziji samo radi demonstracije u ovom primeru. Bolje bi bilo da se switch komanda nalazi u main() delu, a ne u interapt hendleru, ali u ovom primeru to nema neki uticaj na samo izvršavanje.