# Pobieranie wtyczki 
Aby pobrać wtyczkę, należy wejść na 
stronę projektu dostępną na portalu GitHub. Następnie przy kliknięciu na zielony przycisk 
„<> Code” rozwinie się lista z której należy wybrać „Download ZIP” 
***
![image](https://github.com/MilyM/Digital-Image-Composer/assets/47924879/e25aa74e-8c24-454d-a712-1224568e539d)


# Instalacja
Po pobraniu, należy wypakować paczkę danych do folderu. W folderze znajdzie się plik 
„di_composer.zip” wraz z plikami źródłowymi w folderze o nazwie „di_composer”.
Po uruchomieniu oprogramowania QGIS, wybrać z „Menu Plugins” – „Menage and Install Plugins” co otworzy okno dialogowe. We wspomnianym oknie kliknąć na opcję „Install from ZIP”. Po kliknięciu na przycisk do wyszukiwania pliku zip  wybrać plik „di_composer.zip” oraz zatwierdzić. Po kliknięciu przycisku o nazwie „Install Plugin” wtyczka zainstaluje się.
***
![image](https://github.com/MilyM/Digital-Image-Composer/assets/47924879/7af5416d-5aa5-41a1-8678-14a049a8050c)


# Uruchomienie wtyczki
Uruchomienie wtyczki następuje z poziomu oprogramowania QGIS za pomocą przycisku z panelu górnego lub z Menu Raster.
***
![image](https://github.com/MilyM/Digital-Image-Composer/assets/47924879/065b8422-a700-4e49-9e8e-128a0e2e1109)

# Karta Settings 
Zaprojektowana z wykorzystaniem klasy QTabWidget (oznaczenie 1). Wypełnienie elementów wyświetlanych w karcie jest niezbędne do tworzenia kompozycji barwnych. Uzupełnianie są informacje na temat lokalizacji oraz skrótów nazw kanałów. W skład karty wchodzą następujące elementy:
### I. QGroupBox z nazwą „Configuration file – NOT SET” ( w przypadku sukcesu we wczytaniu pliku „Configration file – SET”) (oznaczenie I)  w skład którego wchodzą:
* QLabel – „Number of bands to create”,
* QSpinBox – służący do wybrania liczby kanałów w rastrze, który będzie wynikiem tworzenia kompozycji,
* QButton – przycisk z nazwą „Open Configuration File” otwiera eksplorator plików (QFileDialog) z poziomu którego wybiera się utworzony plik konfiguracyjny (Sekcja Plik konfiguracyjny).
### II. QGroupBox z nazwą „Data Folder” (oznaczenie II):
* QLineEdit do wprowadzenia ścieżki do folderu z danymi satelitarnymi – monochromatyczne obrazy,
* QButton z nazwą „Find” – przycisk otwierający eksplorator plików (QFileDialog) z którego wybrać można folder. Po wybraniu folderu QLineEdit wyświetli tekst z wybraną lokalizacją.
### III. QGroupBox z nazwą „Data output”  (oznaczenie III):
* QLineEdit do wprowadzenia ścieżki do folderu, w którym będą zapisywane pliki: plik konfiguracyjny oraz tworzone kompozycje barwne,
* QButton z nazwą „Find” – przycisk otwierający eksplorator plików (QFileDialog) z którego wybrać można folder. Po wybraniu folderu QLineEdit wyświetli tekst z wybraną lokalizacją.
### IV. QGroupBox z nazwa „Create configuration file” (oznaczenie IV):
* QGroupBox z nazwą „Data file extension”,
* QLineEdit do wprowadzenia rozszerzenia pliku danych satelitarnych,
* QButton z nazwą „Create”, otwierający okno dialogowe QDialog (Sekcja Tworzenie pliku).
***
![image](https://github.com/MilyM/Digital-Image-Composer/assets/47924879/a2f869c4-b88b-4a24-9586-0ac24a51331e)


# Karta Processing
Zaprojektowana z wykorzystaniem klasy QTabWidget (oznaczenie 2). Zawiera narzędzia do tworzenia kompozycji barwnych. Dostępna dopiero po prawidłowym wczytaniu pliku konfiguracyjnego. W skład karty wchodzą następujące elementy:

### V. QGroupBox o nazwie „Composition creator”:
* QScrollArea z elementami QLabel jako numer kanału w rastrze końcowym oraz QComboBox z wybranami przez użytkownia skrótami nazw kanałów (Sekcja Tworzenie pliku). Liczba elementów uzależniona od liczby wybranej w QSpinBox (Sekcja Karta Settings, oznaczenie I). Dodatkowo istnieje możliwość ustawienia kanału jako empty, co utworzy kanał wypełniony zerami,
* QLabel o nazwie „Pixel type”,
* QComboBox z typami danych dla pojedynczego pixela w pliku końcowym. Nazwy zgodne z dokumentacją biblioteki GDAL,
* QLabel o nazwie „Image name”,
* QLineEdit do wpisania nazwy pliku końcowego,
* QButton do uruchomienia algorytmu do tworzenia kompozycji barwnej (plik końcowy).
### VI. QGroupBox o nazwie „Composition – fast mode”
* QComboBox z nazwami tworzonymi na podstawie pliku (Sekcja Tworzenie kompozycji barwnej z wykorzystaniem Fast Mode).
***
![image](https://github.com/MilyM/Digital-Image-Composer/assets/47924879/9f469ad6-9c7c-4955-accb-8faa100d20f5)

# Plik konfiguracyjny
### Opis 
Jest to plik tekstowy o rozszerzeniu ccfg (rysunek). Tworzony przez użytkownika na podstawie dostarczonych danych. Przechowuje informacje o ustawionych ścieżkach: wejścia, wyjścia (pierwsza i druga linia w pliku) oraz nazw rzeczywistych plików wraz z przypisanymi przez użytkownika skrótami (linie od numeru 3). Otwarcie wybranego pliku definiuje we wtyczce zbiór danych wraz ze skrótami z których korzystać będzie użytkownik. 
***
![image](https://github.com/MilyM/Digital-Image-Composer/assets/47924879/abdb6522-c4c6-4540-81c6-85f3c4079fc2)

### Tworzenie pliku
Tworzenie pliku może nastąpić po wcześniejszym ustawieniu ścieżek w karcie Settings oraz podaniu właściwego rozszerzenia danych wejściowych (rysunek 1). Po kliknięciu przycisku QButton o nazwie „Create” utworzone zostanie okno dialogowe QDialog (rysunek 2) w skład którego wchodzą:
* QLabel – „filename”,
* QLineEdit – do ustawienia nazwy pliku konfiguracyjnego – domyślnie: bands,
* QTableWidget – z kolumnami „Filename” - nazwy plików danych wejściowych oraz „Shortcut” – skróty ustawiane przez użytkownika.

Skróty jakie wybierze użytkownik, mogą być formatu liczbowego lub tekstowego. Nazwy skrótów powinny być unikalne. Nieuzupełnienie skrótu wiązać się będzie z pominięciem przy tworzeniu pliku konfiguracyjnego. Po ustawieniu skrótów i kliknięciu OK, utworzy się plik konfiguracyjny o podanej nazwie (domyślnie: „bands”) w lokalizacji podanej w „Output folder” (Sekcja Karta Settings, oznaczenie III)
***
![image](https://github.com/MilyM/Digital-Image-Composer/assets/47924879/58fafc1d-dd5d-4afd-9ec1-7ce7a3eb094d)

Rysuenk 1
***
![image](https://github.com/MilyM/Digital-Image-Composer/assets/47924879/23556253-40ae-4e89-a122-335bf799cb80)

Rysunek 2
***
![image](https://github.com/MilyM/Digital-Image-Composer/assets/47924879/12b9f40a-a436-4c7d-899a-3a6814f4520c)

Zawrtość pliku konfiguracyjnego utworzona na podstawie rysunku 2

### Otwieranie pliku
Otwieranie pliku następuje poprzez kliknięcie przycisku „Open configuration file” (Sekcja Karta Settings, oznaczanie I). Jeśli plik nie został utworzony prawidłowo i program nie mógł go otworzyć, zostanie wyświetlone odpowiednia informacja o błędzie. W przypadku poprawnego otwarcia pliku, karta Processing zostanie odblokowana i zgodnie podaną ilością kanałów (Sekcja Karta Settings, oznaczenie I) zostaną utworzone elementy do tworzenia kompozycji barwnej (Sekcja Karta Processing, oznaczenie V)(rysunek). Automatycznie zostaną ustawione ścieżki danych wejściowych i wyjściowych. Raz utworzony plik można wykorzystywać wiele razy dla tych samych danych.
***
![image](https://github.com/MilyM/Digital-Image-Composer/assets/47924879/17759378-cd50-4738-9376-cd1578167866)

# Tworzenie kompozycji barwnej krok po kroku
### Przykładowe dane - Sentinel-2 o rozdzielczości 60 metrów
![image](https://github.com/MilyM/Digital-Image-Composer/assets/47924879/1bebaa24-d2e7-47b0-8671-64711125424c)

### Utworzenie pliku konfiguracyjnego
![image](https://github.com/MilyM/Digital-Image-Composer/assets/47924879/341167bb-f920-46a4-9db7-b6f287cd9cbb)

### Otwarcie pliku konfiguracyjnego – ustawienie ilości kanałów na 4
![image](https://github.com/MilyM/Digital-Image-Composer/assets/47924879/5d8da164-34d2-4e21-a147-b2a1914c29a6)

### Wybranie kanałóww
Do utworzenia kompozycji True Color zostały wybrany kanały o skrótach 4, 3, 2 odpowiadające kolorom czerwony, zielony, niebeski. Kanał o nr 4 zostanie ustawiony jako „empty” czyli wypełniony zerami. Może zostać wykorzystany jako maska ( kompozycja RGBa). Pixel type UInt16 zgodnie z metadanymi Sentienel-2. Nazwa dowolna – w przykładzie „TrueColor”.
***
![image](https://github.com/MilyM/Digital-Image-Composer/assets/47924879/36fe823a-6779-491c-ba58-4237df2d647c)

### Utworzona kompozycja barwna
Po naciśnięciu przycisku Create (Sekcja Karta Processing, oznaczenie V) zostanie utworzona kompozycja barwna zgodnie z założeniami wypisanymi wyżej. Zapisana zostanie w lokalizacji podanej w „Output data” (Sekcja Karta Settings, oznaczenie III) oraz automatycznie doda się jako warstwa rastrowa do oprogramowania QGIS.
***
![image](https://github.com/MilyM/Digital-Image-Composer/assets/47924879/aaca4bd1-5b92-41ce-be5b-47377793df93)

### Statystyki utworzonej kompozycji
![image](https://github.com/MilyM/Digital-Image-Composer/assets/47924879/bd85f617-e738-4352-95c2-09dc578058f3)

Jak możemy zaważyć zgodnie z rysunkiem, utworzono 4 kanały z czego ostatni jest pusty. Kanały można mieszać w dowolny sposób.

# Fast Mode
### Opis 
W plikach źródłowych istnieje plik o nazwie fastmode.txt (rysunek). Zawiera od najpopularniejsze sposoby tworzenia kompozycji barwnych dla danych Sentinel-2 oraz Landsat-8. Plik można edytować aby dodać autorskie kompozycje, lub zmienić nazwy skrótów. Wtyczka na podstawie pliku tworzy słownik który później wykorzystywany jest do szybkiego ustawiania kanałów oraz nazwy pliku wyjściowego. Jeśli nazwy skrótów wybranych przez użytkownika nie zgadzają się z nazwami, zostaną pominięte bez zgłaszania błędu.
***
![image](https://github.com/MilyM/Digital-Image-Composer/assets/47924879/0e36e3ee-783c-42ab-a3aa-1d7d31e64492)

### Przykładowe działanie dla danych Sentienl-2(Sekcja Tworzenie kompozycji)
Używanie Fast Mode nie różni się od podstawowej procedury. Zamiast ustawiać odpowiednie kanały ręcznie robi to program. Użytkownik po wybraniu odpowiadającej kompozycji klika przycisk „Create” (Sekcja Karta Processing, oznaczenie V) i otrzymuje wynik.
***
![image](https://github.com/MilyM/Digital-Image-Composer/assets/47924879/f44d0834-0d22-47f8-b615-418c822e9736)

### Pliki źródłowe
Projekt aplikacji został stworzony przez wtyczkę Plugin Builder 3. Jest to narzędzie, które ułatwia tworzenie autorskich wtyczek. Tworzy ono wszystkie potrzebne pliki, zgodnie 
z wytycznymi użytkownika, do prawidłowego działania wewnątrz oprogramowania QGIS. Tworzone są również pliki ze skryptami do wdrażania aplikacji, testowania oraz inne szerzej opisane w dokumentacji. Obsługa GUI zgodna z dokumentacja QT dla wykorzystania w języku Python.

### Plik di_composer_dockwidget_base.ui
Jest to plik zawierający dane w formacie xml. Służy do przechowywania elementów graficznego interfejsu użytkownika. Tworzony automatycznie przez wtyczkę Plugin Builder 3. W przypadku aplikacji Digital Image Composer został edytowany do stanu opisanego w sekcjach wyżej . Edycja nastąpiła z poziomu programu QT Designer, który jest dedykowany do tworzenia tego rodzaju plików.

### Plik di_composer_dockwidget.py
Plik zawierający skrypt w języku Python, który obsługuje elementy graficznego interfejsu użytkownika.  Klasa zaimplementowana w skrypcie nosząca nazwie „ComposerDockWidget” dziedziczy z dwóch innych klas: „QDockWidget” oraz „FORM_CLASS”. Pierwsza z nich daje możliwość dokowania okna wtyczki w aplikacji głównej (QGIS), druga natomiast tworzona jest na podstawie pliku z rozszerzeniem „ui”. Poszczególne metody zaimplementowane wewnątrz klasy „QDockWidget” zostały opisane bezpośrednio w kodzie źródłowym za pomocą komentarzy.

### Plik tools.py
Plik zawierający skrypt w języku Python, zawierający funkcje obsługi plików tekstowych, folderów oraz tworzenia kompozycji barwnych. Każda funkcja zawiera opis działania oraz parametrów wejściowych i wyjściowych. Funkcje zostały stworzone z myślą do wykorzystania przy innych projektach.

### Plik settings_dialog.ui
Jest to plik zawierający dane wyglądu graficznego interfejsu użytkownika. Utworzony z wykorzystaniem QT Designer. Zawiera elementy opisane w sekcji Tworzenie pliku

### Plik settings_dialog.py
	Plik obsługujący GUI zawarte w pliku z rozszerzeniem „ui”. Klasa zawarta w skrypcie o nazwie „SettingsDialog” dziedziczny z dwóch klas: „QDialog”, która jest oknem bazowym, oraz „FORM_CLASS” zawierająca poszczególne elementy opisane w sekcji Tworzenie pliku.

### Plik fastmode.txt
Plik tekstowy potrzebny do działania modułu fast mode. Zawiera informacje odnośnie kolejności kanałów dla danej kompozycji w zależności od satelity i przyjętych skrótów nazw kanałów. Aby dodać kolejne możliwości tworzenia kompozycji należy edytować plik. Każda nowa linia zawiera inną kompozycje. Aby wtyczka działała prawidłowo każda linia pliku powinna zostać utworzona według schematu:
 
**nazwa_satelity;nazwa_kompozycji;kanał1,kanał2,kanał3**

Plik obsługiwany za pomocą funkcji zawartej w pliku tools.py o nazwie „read_fastmode”. 



