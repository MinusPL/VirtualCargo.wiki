W VirtualCargo od wersji Alpha 0.1.3 istnieje możliwość dodania swoich własnych tłumaczeń (np. ładunków) lub języka.   
Należy jednak pamiętać, że będą one działać jedynie osobom które je posiadają.  
Przed rozpoczęciem prac, dla ułatwienia orientacji w plikach .aff możesz pobrać specjalnie przygotowaną dla tego rozszerzenia składnię do Notepada++ oraz odwiedzić stronę z kodami języków - [Klik!](https://virtualcargo.cba.pl/showthread.php?tid=19)

## Własne tłumaczenia.  
Aby dodać swoje własne tłumaczenia np. nazwy ładunków z modyfikacji, należy posiadać ich ID.  
W przypadku ładunków, ID jest to wartość podana jako `cargo_data` w pliku `def/cargo/plik.sii`,  
w przypadku ciągników, jest to wartość `accessory_truck_data` w pliku `def/vehicle/truck/nazwa.ciągnika/data.sii`

***
**1.** Pracę należy rozpocząć od wejścia do katalogu `assets/languages/twój_JĘZYK/`.
***
**2.** Kopiujemy lub tworzymy nowy plik tekstowy z rozszerzeniem **.aff** i nazywamy go dowolnie.
> Byle nie languages.aff ponieważ on wygląda nieco inaczej

***
**3.** Tworzymy następującą strukturę:  
![localized_strings](https://cloud.githubusercontent.com/assets/10326979/9599063/f3932914-5090-11e5-8d3e-85e0ca6772a7.png)
* **localized_strings** - definiuje wszystkie wartości podane w klamrach jako tłumaczenia.
* **nasze_id** - jest to ID naszego ładunku lub ciągnika. W wypadku ładunków, nie posiada ono przedrostka takiego jak `cargo.`, natomiast w przypadku pojazdów już tak (vehicle.).  
Wszystko co znajduje za znakiem `=` jest tłumaczeniem.

> Na chwilę obecną w programie ciągle się coś zmienia, więc może się zdarzyć, że wartości po "=" będą w przyszłych wersjach wymagały użycia cudzysłowów (="moje tłumaczenie") lecz nie należy tego robić teraz.  

***
**4.** Po zapisaniu, otwieramy `language.aff` w którym musimy zdefiniować nasz nowy plik.  
Jest to bardzo proste. Wystarczy w nowej linii dopisać `include: nasz_plik.aff`  
***

## Własny język.
Stworzenie własnego języka jest niewiele bardziej złożone od tłumaczeń. Prócz przetłumaczenie interfejsu, ładunków itd. nie wymaga on wiele więcej.
***
**1.** Pracę należy rozpocząć od wejścia do katalogu `assets/languages/` i skopiowania folderu na którym będziemy pracowali (np. en_GB) oraz zmianie jego nazwy (co jest oczywiste).
***
**2.** Musimy teraz zarejestrować nasz nowy język. Aby to zrobić należy otworzyć `language_registry.aff`:  
![language_registry](https://cloud.githubusercontent.com/assets/10326979/9599622/848a2194-5095-11e5-9e07-31c47d7ede5d.png)  
* **language_registry** - definiuje wszystkie wartości podane w klamrach jako języki.  
* **language** - definiuje język, a wartości podane w klamrach są jego definicjami.  
* **name** - Nazwa języka np. Niemiecki, Włoski ...  
* **id** - wartość którą wpisujemy w pliku konfiguracyjnym w celu załadowania języka. Ważne, aby była taka sama jak nazwa folderu.  

***
**3.** Kopiujemy language wraz z jego zawartością, oraz zmieniamy wartości wedle naszego uznania.
