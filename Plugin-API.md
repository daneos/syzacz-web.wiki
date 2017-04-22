## Plugin API
Plugin jest dostępny jako moduł:  
`from syzaczweb.plugins import some_plugin`     
Inicjalizacja pluginu:  
`some_plugin.init(env)`  
Zmienna `env` to słownik zawierający wszystkie funkcje prekazane do pluginu przez Core w formacie:
```
{
    "nazwa_funkcji": <wskaźnik>
}
```
Pobranie listy URLi:  
`urls = some_plugin.urls()`  
Lista adresów powinna mieć format:  
```
[
    "%s/funkcja/%s/...",      # adres url (wyrażenie regularne)
    "funkcja",                # nazwa funkcji callback w module
    "template"                # ścieżka do HTML template dla danej funkcji (jeśli nie ma to None)
]
```
Ogólny format adresu URL wewnątrz aplikacji:  
`%s/<funkcja>/%s/<ścieżka>/<parametry>`  
Pierwszy `%s` zostanie zatąpiony adresem bazowym aplikacji, drugi `%s` wyrażeniem regularnym łapiącym ID sesji.
`<funkcja>` to dowolna nazwa funkcji pluginu. `<ścieżka>` i `<parametry>` są do wykorzystania przez plugin.  

Funkcja callback musi przyjmować przynajmniej 2 parametry:
* request [Django HttpRequest](https://docs.djangoproject.com/en/1.10/ref/request-response/#httprequest-objects)
* sessid (string, ID sesji, musi być jako keyword argument)  

oraz wszystkie inne parametry zdefiniowane w adresie URL.  
Powinna zwracać wynik w formacie Pythonowego słownika.  
  
Plugin musi udostępniać funkcję `version()` zwracającą krotkę z trzema wartościami `int`, np. `(1,0,2)`.