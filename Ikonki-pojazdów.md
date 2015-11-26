W VirtualCargo od wersji Alpha 0.1.3 istnieje możliwość dodania swoich własnych ikonek pojazdów z modów.  
Należy jednak pamiętać, że będą one działać jedynie osobom które je posiadają.  
Jedynymi potrzebnymi nam programami będzie dowolny edytor tekstu oraz grafiki (np. Notepad, Gimp)  
Przed rozpoczęciem prac, dla ułatwienia orientacji w plikach .aff możesz pobrać specjalnie przygotowaną dla tego programu składnię do Notepada++ - [Klik!](http://virtualcargo.cba.pl/showthread.php?tid=19)  

## Dodawanie ikonek.  
Gdy program nie znajdzie odpowiedniego obrazka dla pojazdu z modyfikacji, domyślnie ustawia mu nudnawą, szarą ikonkę. Dzieje się tak, ponieważ jedynymi ikonkami jakie zawiera program, są obrazki podstawowych ciężarówek dostępnych w grze. Można to łatwo zmienić. Aby móc cokolwiek zacząć zrobić, należy posiadać ID pojazdu.  
Jest to wartość `accessory_truck_data` w pliku `def/vehicle/truck/nazwa.ciągnika/data.sii`  

***
**1.** Pracę można rozpocząć od wejścia do katalogu `assets/textures/trucks/` i stworzenia w nim swojej ikonki w rozmiarze **maksymalnie 100x100px**. Nazywamy ją wedle naszego uznania.  
***
**2.** Przechodzimy do katalogu `assets/trucks/` gdzie tworzymy plik tekstowy z rozszerzeniem .aff. Plik ten będzie definiował nam naszą ikonkę.  
***
**3.** Tworzymy następującą strukturę:  
![trucks](https://cloud.githubusercontent.com/assets/10326979/9674108/b582af3c-52ac-11e5-9d27-29faabde088e.png)  
* **vehicle.truck.id** - jest to ID naszego pojazdu.  
* **truck_image** - nazwa naszego obrazka. Ścieżka docelowa jak i format mogą być dowolne.  

***
**4.** Po zapisaniu, otwieramy `trucks_registry.aff` w którym musimy zdefiniować nasz nowy plik.  
Jest to bardzo proste. Wystarczy w nowej linii dopisać `include: nasz_plik.aff`  
***