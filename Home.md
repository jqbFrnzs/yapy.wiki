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






