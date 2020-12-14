## Импортируемые библиотеки/модули/функции:

`from django.urls import path` - функция path задает сопоставление определенного маршрута с функцией обработки

`from .views import *` - импортируем все из файла views.py

***

## Вызываемые функции:

`path('customers', customers_list, name='customers_list_url')`
URL запрос 'customers' будет обработан методом customers_list

_Параметры функции:_
* 'customers' - строка с URL запросом
* customers_list - метод обработки запроса

***

`path('customer/create/', CustomerCreate.as_view(), name='customer_create_url')`
URL запрос 'customers' будет обработан методом CustomerCreate.as_view()

_Параметры функции:_
* 'customer/create/' - строка с URL запросом
* CustomerCreate.as_view() - метод обработки запроса
* name='customer_create_url' -  имя позволяющее вызвать данную функцию path в коде

***

`path('customer/<str:id>/', CustomerDetail.as_view(), name='customer_ditail_url')`
URL запрос 'customer/<str:id>/' будет обработан методом CustomerDetail.as_view()

_Параметры функции:_
* 'customer/<str:id>/' - строка с URL запросом
* CustomerDetail.as_view() - метод обработки запроса
* name='customer_ditail_url' -  имя позволяющее вызвать данную функцию path в коде

***

`path('customer/<str:id>/update', CustomerUpdate.as_view(), name='customer_update_url')`
URL запрос 'customer/<str:id>/update' будет обработан методом CustomerUpdate.as_view()

_Параметры функции:_
* 'customer/<str:id>/update' - строка с URL запросом
* CustomerUpdate.as_view() - метод обработки запроса
* name='customer_update_url'' -  имя позволяющее вызвать данную функцию path в коде

***

`path('customer/<str:id>/delete', CustomerDelete.as_view(), name='customer_delete_url')`
URL запрос 'customer/<str:id>/delete' будет обработан методом CustomerDelete.as_view()

_Параметры функции:_
* 'customer/<str:id>/delete' - строка с URL запросом
* CustomerDelete.as_view() - метод обработки запроса
* name='customer_delete_url' -  имя позволяющее вызвать данную функцию path в коде

***