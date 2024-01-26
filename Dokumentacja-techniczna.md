# Pobieranie wtyczki 
Aby pobrać wtyczkę, należy wejść na 
stronę projektu dostępną na portalu GitHub. Następnie przy kliknięciu na zielony przycisk 
„<> Code” rozwinie się lista z której należy wybrać „Download ZIP” 

![image](https://github.com/MilyM/Digital-Image-Composer/assets/47924879/e25aa74e-8c24-454d-a712-1224568e539d)


# Instalacja
Po pobraniu, należy wypakować paczkę danych do folderu. W folderze znajdzie się plik 
„di_composer.zip” wraz z plikami źródłowymi w folderze o nazwie „di_composer”.
Po uruchomieniu oprogramowania QGIS, wybrać z „Menu Plugins” – „Menage and Install Plugins” co otworzy okno dialogowe. We wspomnianym oknie kliknąć na opcję „Install from ZIP”. Po kliknięciu na przycisk do wyszukiwania pliku zip  wybrać plik „di_composer.zip” oraz zatwierdzić. Po kliknięciu przycisku o nazwie „Install Plugin” wtyczka zainstaluje się.

![image](https://github.com/MilyM/Digital-Image-Composer/assets/47924879/7af5416d-5aa5-41a1-8678-14a049a8050c)


# Uruchomienie wtyczki
Uruchomienie wtyczki następuje z poziomu oprogramowania QGIS za pomocą przycisku z panelu górnego lub z Menu Raster.

![image](https://github.com/MilyM/Digital-Image-Composer/assets/47924879/065b8422-a700-4e49-9e8e-128a0e2e1109)

# Karta Settings 
Zaprojektowana z wykorzystaniem klasy QTabWidget (oznaczenie 1). Wypełnienie elementów wyświetlanych w karcie jest niezbędne do tworzenia kompozycji barwnych. Uzupełnianie są informacje na temat lokalizacji oraz skrótów nazw kanałów. W skład karty wchodzą następujące elementy:
1. QGroupBox z nazwą „Configuration file – NOT SET” ( w przypadku sukcesu we wczytaniu pliku „Configration file – SET”) (oznaczenie I)  w skład którego wchodzą:
* QLabel – „Number of bands to create”,
* QSpinBox – służący do wybrania liczby kanałów w rastrze, który będzie wynikiem tworzenia kompozycji,
* QButton – przycisk z nazwą „Open Configuration File” otwiera eksplorator plików (QFileDialog) z poziomu którego wybiera się utworzony plik konfiguracyjny (Sekcja Plik konfiguracyjny).
2. QGroupBox z nazwą „Data Folder” (oznaczenie II):
* QLineEdit do wprowadzenia ścieżki do folderu z danymi satelitarnymi – monochromatyczne obrazy,
* QButton z nazwą „Find” – przycisk otwierający eksplorator plików (QFileDialog) z którego wybrać można folder. Po wybraniu folderu QLineEdit wyświetli tekst z wybraną lokalizacją.
3. QGroupBox z nazwą „Data output”  (oznaczenie III):
* QLineEdit do wprowadzenia ścieżki do folderu, w którym będą zapisywane pliki: plik konfiguracyjny oraz tworzone kompozycje barwne,
* QButton z nazwą „Find” – przycisk otwierający eksplorator plików (QFileDialog) z którego wybrać można folder. Po wybraniu folderu QLineEdit wyświetli tekst z wybraną lokalizacją.
4. QGroupBox z nazwa „Create configuration file” (oznaczenie IV):
* QGroupBox z nazwą „Data file extension”,
* QLineEdit do wprowadzenia rozszerzenia pliku danych satelitarnych,
* QButton z nazwą „Create”, otwierający okno dialogowe QDialog (Sekcja Tworzenie pliku).
