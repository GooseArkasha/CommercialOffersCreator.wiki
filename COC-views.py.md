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

`def render_to_pdf(template_src, context_dict={}):
	template = get_template(template_src)
	html  = template.render(context_dict)
	result = BytesIO()
	pdf = pisa.pisaDocument(BytesIO(html.encode("ISO-8859-1")), result)
	if not pdf.err:
		return HttpResponse(result.getvalue(), content_type='application/pdf')
	return None`
Возвращает отрендеренный пдф документ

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

`class CustomerCreate(LoginRequiredMixin, ObjectCreateMixin, View):
    form_model = CustomerForm
    template  = 'COC/customer_create.html'
    raise_exeption = True`
Класс для создания клиента

_Поля данных:_

* model - поле данных родительского класса ObjectCreateMixin
* template - поле данных родительского класса ObjectCreateMixin
* raise_exeption - поле данных родительского класса LoginRequiredMixin

***

`class ProductCreate(LoginRequiredMixin, ObjectCreateMixin, View):
    form_model = ProductForm
    template  = 'COC/product_create.html'
    raise_exeption = True`
Класс для создания товара

_Поля данных:_

* model - поле данных родительского класса ObjectCreateMixin
* template - поле данных родительского класса ObjectCreateMixin
* raise_exeption - поле данных родительского класса LoginRequiredMixin

***

`class PriceGroupCreate(LoginRequiredMixin, ObjectCreateMixin, View):
    form_model = PriceGroupFrom
    template  = 'COC/price_group_create.html'
    raise_exeption = True`
Класс для создания прайс-группы

_Поля данных:_

* model - поле данных родительского класса ObjectCreateMixin
* template - поле данных родительского класса ObjectCreateMixin
* raise_exeption - поле данных родительского класса LoginRequiredMixin

***

`class CommercialOfferCreate(LoginRequiredMixin, ObjectCreateMixin, View):
    form_model = CommercialOfferForm
    template  = 'COC/commercial_offer_create.html'
    raise_exeption = True`
Класс для создания КП

_Поля данных:_

* model - поле данных родительского класса ObjectCreateMixin
* template - поле данных родительского класса ObjectCreateMixin
* raise_exeption - поле данных родительского класса LoginRequiredMixin

***

`class CustomerUpdate(LoginRequiredMixin, ObjectUpdateMixin, View):
    model = Customer
    model_form = CustomerForm
    template = 'COC/customer_update.html'
    raise_exeption = True`
Класс для изменения клиента

_Поля данных:_

* model - поле данных родительского класса ObjectUpdateMixin
* template - поле данных родительского класса ObjectUpdateMixin
* model_form - поле данных родительского класса ObjectUpdateMixin
* raise_exeption - поле данных родительского класса LoginRequiredMixin

***

`class ProductUpdate(LoginRequiredMixin, ObjectUpdateMixin, View):
    model = Product
    model_form = ProductForm
    template = 'COC/product_update.html'
    raise_exeption = True`
Класс для изменения товара

_Поля данных:_

* model - поле данных родительского класса ObjectUpdateMixin
* template - поле данных родительского класса ObjectUpdateMixin
* model_form - поле данных родительского класса ObjectUpdateMixin
* raise_exeption - поле данных родительского класса LoginRequiredMixin

***

`class PriceGroupUpdate(LoginRequiredMixin, ObjectUpdateMixin, View):
    model = PriceGroup
    model_form = PriceGroupFrom
    template = 'COC/price_group_update.html'
    raise_exeption = True`
Класс для изменения прайс-группы

_Поля данных:_

* model - поле данных родительского класса ObjectUpdateMixin
* template - поле данных родительского класса ObjectUpdateMixin
* model_form - поле данных родительского класса ObjectUpdateMixin
* raise_exeption - поле данных родительского класса LoginRequiredMixin

***

`class CommercialOfferUpdate(LoginRequiredMixin, ObjectUpdateMixin, View):
    model = CommercialOffer
    model_form = CommercialOfferForm
    template = 'COC/commercial_offer_update.html'
    raise_exeption = True`
Класс для изменения КП

_Поля данных:_

* model - поле данных родительского класса ObjectUpdateMixin
* template - поле данных родительского класса ObjectUpdateMixin
* model_form - поле данных родительского класса ObjectUpdateMixin
* raise_exeption - поле данных родительского класса LoginRequiredMixin

***

`class CustomerDelete(LoginRequiredMixin, ObjectDeleteMixin, View):
    model = Customer
    template = 'COC/customer_delete.html'
    redirect_url = 'customers_list_url'
    raise_exeption = True`
Класс для удаления клиента

_Поля данных:_

* model - поле данных родительского класса ObjectDeleteMixin
* template - поле данных родительского класса ObjectDeleteMixin
* redirect_url - поле данных родительского класса ObjectDeleteMixin
* raise_exeption - поле данных родительского класса LoginRequiredMixin

***

`class ProductDelete(LoginRequiredMixin, ObjectDeleteMixin, View):
    model = Product
    template = 'COC/product_delete.html'
    redirect_url = 'products_list_url'
    raise_exeption = True`
Класс для удаления товара

_Поля данных:_

* model - поле данных родительского класса ObjectDeleteMixin
* template - поле данных родительского класса ObjectDeleteMixin
* redirect_url - поле данных родительского класса ObjectDeleteMixin
* raise_exeption - поле данных родительского класса LoginRequiredMixin

***

`class PriceGroupDelete(LoginRequiredMixin, ObjectDeleteMixin, View):
    model = PriceGroup
    template = 'COC/price_group_delete.html'
    redirect_url = 'price_groups_list_url'
    raise_exeption = True`
Класс для удаления прайс-группы

_Поля данных:_

* model - поле данных родительского класса ObjectDeleteMixin
* template - поле данных родительского класса ObjectDeleteMixin
* redirect_url - поле данных родительского класса ObjectDeleteMixin
* raise_exeption - поле данных родительского класса LoginRequiredMixin

***

`class CommercialOfferDelete(LoginRequiredMixin, ObjectDeleteMixin, View):
    model = CommercialOffer
    template = 'COC/commercial_offer_delete.html'
    redirect_url = 'commercial_offers_list_url'
    raise_exeption = True`
Класс для удаления КП

_Поля данных:_

* model - поле данных родительского класса ObjectDeleteMixin
* template - поле данных родительского класса ObjectDeleteMixin
* redirect_url - поле данных родительского класса ObjectDeleteMixin
* raise_exeption - поле данных родительского класса LoginRequiredMixin

***

`class ViewPDF(View):
  def get(self, request, id, *args, **kwargs):
    commercialoffer = CommercialOffer.objects.get(id=id)
    commercialoffer.total = Decimal('0.00')
    for product in commercialoffer.products.all():
        commercialoffer.total = commercialoffer.total + product.list_price
    print(commercialoffer.total)
    pdf = render_to_pdf('COC/pdf_template.html', context_dict={'seller': seller, 'commercialoffer':commercialoffer})
    return HttpResponse(pdf, content_type='application/pdf')`
Класс для Отображения КП как pdf документа

_Функции:_
* get - отображает отрендеренный документ КП

***

`class DownloadPDF(View):
  def get(self, request, id, *args, **kwargs):
    commercialoffer = CommercialOffer.objects.get(id=id)
    commercialoffer = CommercialOffer.objects.get(id=id)
    commercialoffer.total = Decimal('0.00')
    for product in commercialoffer.products.all():
        commercialoffer.total = commercialoffer.total + product.list_price
    print(commercialoffer.total)
    pdf = render_to_pdf('COC/pdf_template.html', context_dict={'seller': seller, 'commercialoffer':commercialoffer})
    response = HttpResponse(pdf, content_type='application/pdf')
    filename = "CommercialOffer_%s.pdf" %(str(commercialoffer.id))
    content = "attachment; filename='%s'" %(filename)
    response['Content-Disposition'] = content
    return response`
Класс для вызова диалога для скачивания КП

_Функции:_
* get - отображает диалог для скачивания отрендеренного документа КП

***