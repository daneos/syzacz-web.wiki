* Kod każdego pluginu powinien być w osobnym folderze pod folderem `plugins` w katalogu głównym repozytorium
* Pluginy powinny używać systemu `GNU make` do kompliacji
* Obiekty tymczasowe kompilacji powinny być tworzone w folderach pluginów
* Wynik kompilacji (biblioteka współdzielona `.so`) powinna być tworzona bezpośrednio w folderze `plugins`
* Dobrze byłoby zrobić `Makefile` globalne, które buduje wszystkie pluginy na raz
* Biblioteki używane przez kilka pluginów powinny być w `plugins/lib`