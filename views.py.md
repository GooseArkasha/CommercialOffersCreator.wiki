## Импортируемые библиотеки/модули/функции:

`from django.shortcuts import redirect` - функция для перенаправления в другой метод


***

## Функции:

`def redirect_COC(request):
    return redirect('commercial_offers_list_url', permanent=True)`
URL запрос 'admin/' будет обработан методом admin.site.urls

_Параметры функции:_
* request - объект request хранит данные о запросе

_Возвращаемое значение:_
redirect('commercial_offers_list_url', permanent=True)` - результат функции redirect
***
