Serwer udostępnia następujące funkcje:  
* `str sessid(request)` - pobiera id sesji z requestu
* `void log(str)` - dodaje wiadomość do logu
* `Model getModel(str)` - zwraca model [Django Model](https://docs.djangoproject.com/en/1.10/ref/models/instances/#django.db.models.Model) służący do manipulacji danymi w MySQLu
* `obj get_object_or_404(Model, **kwargs)` - skrót służacy do pobierania obiektów z bazy danych (jako kwargs podajemy po czym chcemy filtrować np `get_object_or_404(User, uid=<user_id>)`)  
* `Version version()` - zwraca wersję serwera w postaci obiektu `core.version.Version`

Do tego dojdą jeszcze funkcje do manipulacji danymi w LDAPie.  
Lista rzeczy udostępnianych przez Core będzie rozbudowywana w zależności od potrzeb.