## Импортируемые библиотеки/модули/функции:

`from django.shortcuts import render` - функция позволяет передавать html документы, передавать параметры, подставляемые в шаблоны

`from django.shortcuts import redirect` - функция позволяет производить редирект на другие страницы

`from django.views.generic import View` - подключение класса view

`from django.contrib.auth.mixins import LoginRequiredMixin` - миксин. Подмешивается в классы для авторизации

`from xhtml2pdf import pisa` - библиотека для формирования PDF Документов

***

## Функции:

`def customers_list(request):
    customers = Customer.objects.all()
    return render(request, 'COC/customers_list.html', context={'customers': customers})`
Получает запрос на отображение всех клиентов, получает из БД список клиентов. После ее вызова пользователю показывается этот список

_Параметры функции:_
* request - объект класса с данными о запросе

_Возвращаемое значение:_
* результат работы функции render(request, 'COC/customers_list.html', context={'customers': customers})

***

`def products_list(request):
    products = Product.objects.all()
    return render(request, 'COC/products_list.html', context={'products': products})`
Получает запрос на отображение всех товаров, получает из БД список товаров. После ее вызова пользователю показывается этот список

_Параметры функции:_
* request - объект класса с данными о запросе

_Возвращаемое значение:_
* результат работы функции render(request, 'COC/products_list.html', context={'products': products})

***

`def price_groups_list(request):
    pricegroups = PriceGroup.objects.all()
    return render(request, 'COC/price_groups_list.html', context={'pricegroups': pricegroups})`
Получает запрос на отображение всех прайс-групп, получает из БД список прайс-групп. После ее вызова пользователю показывается этот список

_Параметры функции:_
* request - объект класса с данными о запросе

_Возвращаемое значение:_
* результат работы функции render(request, 'COC/price_groups_list.html', context={'pricegroups': pricegroups})

***

`def commercial_offers(request):
    commercialoffers = CommercialOffer.objects.all()
    return render(request, 'COC/commercial_offers_list.html', context={'commercialoffers': commercialoffers})`
Получает запрос на отображение всех КП, получает из БД список КП. После ее вызова пользователю показывается этот список

_Параметры функции:_
* request - объект класса с данными о запросе

_Возвращаемое значение:_
* результат работы функции render(request, 'COC/commercial_offers_list.html', context={'commercialoffers': commercialoffers})

***

## Классы:

`class CustomerDetail(ObjectsDetailMixin, View):
    model = Customer
    template = 'COC/customer_ditail.html'`
Класс для отображения данных о конкретном заказчике

_Поля данных:_

* model - поле данных родительского класса ObjectsDetailMixin
* template - поле данных родительского класса ObjectsDetailMixin

***

`class ProductDetail(ObjectsDetailMixin, View):
    model = Product
    template = 'COC/product_ditail.html'`
Класс для отображения данных о конкретном товаре

_Поля данных:_

* model - поле данных родительского класса ObjectsDetailMixin
* template - поле данных родительского класса ObjectsDetailMixin

***

`class PriceGroupDetail(ObjectsDetailMixin, View):
    model = PriceGroup
    template = 'COC/price_groups_ditail.html'`
Класс для отображения данных о конкретной прайс-группе

_Поля данных:_

* model - поле данных родительского класса ObjectsDetailMixin
* template - поле данных родительского класса ObjectsDetailMixin

***

`class CommercialOfferDetail(ObjectsDetailMixin, View):
    model = CommercialOffer
    template = 'COC/commercial_offer_ditail.html'`
Класс для отображения данных о конкретном КП
_Поля данных:_

* model - поле данных родительского класса ObjectsDetailMixin
* template - поле данных родительского класса ObjectsDetailMixin

***

