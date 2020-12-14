## Импортируемые библиотеки/модули/функции:

`from django.contrib import admin` - библиотека для использования встроенной админ-панели Django

`from django.urls import path` - функция path задает сопоставление определенного маршрута с функцией обработки

`from django.urls import include` - функция include позволяет подключить файл url.py приложения COC

`from .views import redirect_COC` - подключение функции обработчика из файла views.py

***

## Функции:

`path('admin/', admin.site.urls)`
URL запрос 'admin/' будет обработан методом admin.site.urls

_Параметры функции:_
* 'admin/' - строка с URL запросом
* admin.site.urls - метод обработки запроса

***

`path('COC/', include('COC.urls'))`
При получении URL запроса 'COC/' поиск будет продолжен в файле COC/urls.py

_Параметры функции:_
* 'COC/' - строка с URL запросом
* include('COC.urls') - метод обработки запроса

***

`path('', redirect_COC)`
При получении URL запроса '' будет вызван метод redirect_COC из файла views.py

_Параметры функции:_
* '' - строка с URL запросом
* iredirect_COC - метод обработки запроса