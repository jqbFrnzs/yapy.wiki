# Technologie Obiektowe - projekt
### Kielce, 2023r
### Grupa projektowa: Jakub Francuz
### Informatyka 2 stopień, 1rok, 2 semestr
_______________________________________
**Temat projektu: Object YAML Mapper**
_______________________________________

## 1) Założenia systemu
System ma za zadanie parsować (tłumaczyć) struktury zapisane w składni języka znacznikowego
YAML do obiektów python. Nazwano go yapy (Yaml-to-Python) oraz odwrotnie tj. Tłumaczenia
struktur python do składni YAML. Całość została napisana zgodnie z paradygmatem obiektowym
(OOP) - tak jak zostało to przedstawione w wytycznych projektowych przez prowadzącego zajęcia
z przedmiotu Technologie Obiektowe.

![image](https://github.com/jqbFrnzs/yapy/assets/61844166/b4c79e5d-ece7-4d4e-bd6b-63294270b87c)


## 2) Technologie
Do napisania oprogramowania wykorzystano:
• IDE – Visual Studio Code
• Język programowania Python wraz z bibliotek standardową
• Web framework Flask
• Powłoka bash shell
• System kontroli wersji Git

## 3) Funkcjonalności
System ma za zadanie przetworzyć struktury YAML’owe do struktur obiektowych języka Python.
Całość interakcji z systemem opiera się na wpisywaniu/wklejaniu struktur YAML lub Python do
okien tekstowych, wygenerowanych we frameworku webowym Flask oraz naciśnięciu przycisku
pod oknem tekstowym (button) wykonującym akcję i przekierowującym użytkownika do strony z
treścią wyjściową procesu parsowania wyświetlającą rezultat końcowy - oczekiwany.
<br>
<br>
<br>
<br>
![image](https://github.com/jqbFrnzs/yapy/assets/61844166/8848f1f5-d877-4324-857d-3becd1a81215)
<br>
<br>
<br>
<br>
![image](https://github.com/jqbFrnzs/yapy/assets/61844166/4fd3eda7-f0cd-4faf-be3e-3a387342f162)
<br>
<br>
<br>
<br>
![image](https://github.com/jqbFrnzs/yapy/assets/61844166/ffe7d02f-e6bc-435e-b128-7ce6f21134ee)
<br>
<br>
<br>
<br>
![image](https://github.com/jqbFrnzs/yapy/assets/61844166/5804e792-8929-497c-9bce-cd604ac49d86)
<br>
<br>
<br>
<br>
## 4) Uruchamianie aplikacji
Projekt jest obecny w repozytorium Github pod adresem: https://github.com/jqbFrnzs/yapy.git
Można go pobrać np. Za pomocą polecenia git clone
Będąc w głównym folderze z plikami źródłowymi przechodzimy do folderu .venv/Scripts/
A następnie z poziomu powłoki bash uruchamiamy skrypt `activate` , są w tym folderze dostępne
również skrypty umożliwiające aktywację z poziomu windowsowego cmd lub powershell. Teraz
uruchomione jest wirtualne środowisko python z wszystkimi zależnościami potrzebnymi do
uruchomienia web servera Flask na środowisku localhost.
<br>
<br>
<br>
<br>
![image](https://github.com/jqbFrnzs/yapy/assets/61844166/ae416eb3-9f6d-4f54-b80e-0779683ee5a4)
<br>
<br>
<br>
<br>
Następnie wracamy do folderu z plikami kodu źródłowego, tam gdzie obecny jest plik hello.py i
uruchamiamy projekt poleceniem:
`flask --app hello run`
Uruchomiony serwer wskazuje nam adres I port na którym mamy dostęp do aplikacji webowej z systemem
do parsoweania. (127.0.0.1:5000). W konsoli będą widoczne zapytania http/https wysyłane do serwera oraz
kody http zwracane w ramach interakcji z serwerem (przydatne do debugowania).
<br>
<br>
<br>
<br>
![image](https://github.com/jqbFrnzs/yapy/assets/61844166/58b7247f-70b4-48da-a715-d830525467b1)
## 5) Implementacja
Struktura projektu prezentuje się w następujący sposób:
<br>
<br>
<br>
<br>
![image](https://github.com/jqbFrnzs/yapy/assets/61844166/9c72a06e-48e3-4c0b-8926-ddb5ebfdc2b6)
<br>
<br>
<br>
<br>
## Opis funkcjonalności:<br><br>
W pliku py_parser.py znajduje się klasa PythonParser odpowiedzialna za funkcjonalności związanymi z
parsowaniem struktur języka Python do struktur YAML. Jej główna metoda to `parse_to_yaml()` -
analizuje ona input struktury Python wprowadzonej w oknie tekstowym I na jego podstawie
transformuje go do formatu YAML.<br><br>
W pliku **yml_parser.py** znajduje się klasa YamlParser odpowiedzialna za funkcjonalności związanymi z
parsowaniem struktur języka Python do struktur YAML. Jej główna metoda to `parse_to_python()` -
analizuje ona input struktury YAML wprowadzonej w oknie tekstowym I na jego podstawie transformuje
go do formatu obiektu języka docelowego, w tym przypadku do Pythona.<br><br>
Plik **hello.py** stanowi główny entry point programu, definiuje on ścieżkę (route) dla web frameworka
python, która odpowiada za obsługę zapytań HTTP/HTTPS Get oraz Post dla root katalogu (/) aplikacji.
Tworzone są w nim 2 obiekty klas Parsera YAML jak i Python. W zależności od tego które okna tekstowe
zostaną wypełnione I który przycisk kliknięty przez użytkownika - dokonują one obsłużenia (handlingu)
logiki serializacji lub deserializacji wprowadzonych struktur.<br><br>
Plik **index.html** to główny plik, w którym renderowany jest dynamicznie przez Flaska główny interfejs
programu. Posiada on formularze html, na których podstawie, w przypadku wypełnienia strukturami
przez użytkownika obsługiwane są dynamicznie przez Flask za pomocą sprecyzowanych wyrażeń
warunkowych.<br><br>
Plik **output.html** zostaje wypełniony danymi wyjściowymi dla parsowania w zależności od wybrania typu
parsowania. Użytkownikowi zostaje automatycznie zwrócona ta strona przez aplikację po kliknięciu
przycisku dla wybranego typu parsowania. W pliku znajduje się jeden znacznik html `<pre>{{ yaml_output`
`}}</pre>` - przechowuje on wartość renderowaną przez silnik JINJA2 dostępny w frameworku Flask.<br><br><br>
## 5) Wnioski
Projekt pozwolił zapoznać się z wzorcami projektowymi oraz rozwinąć świadomość odnośnie
obiektowego paradygmatu w kontekście programowania. Całość projektu udało się zrealizować zgodnie
z zadaną tematyką oraz wskazanymi wytycznych.









