## Импортируемые библиотеки/модули/функции:

`from django.db import models` - модуль для работы с бд

***

## Классы:

**PriceGroup**

`class PriceGroup(models.Model):
    denomination = models.CharField(max_length=150, db_index=True)
    id = models.AutoField(primary_key=True)

    def __str__(self):
        return self.denomination

    def get_absolut_url(self):
        return reverse('price_group_ditail_url', kwargs={'id': self.id})

    def get_update_url(self):
        return reverse('price_group_update_url', kwargs={'id': self.id})

    def get_delete_url(self):
        return reverse('price_group_delete_url', kwargs={'id': self.id})`
Класс для прайс-групп

_Поля данных:_
* denomination  - название, текстовое поле
* id  - id

_Функции:_
* __str__  - возвращает строку с данными экземпляра класса
* get_absolut_url - возвращает путь до страницы с информацией о элементе
* get_update_url - возвращает путь до страницы изменения элемента
* get_delete_url - возвращает путь до страницы удаления элемента

***

**Customer**

`class Customer(models.Model):
    denomination = models.CharField(max_length=150, db_index=True)
    id = models.AutoField(primary_key=True)
    address = models.CharField(max_length=150)
    index = models.CharField(max_length=6)
    telephone = models.CharField(max_length=11)
    contactPersonPhoneNumber = models.CharField(max_length=11, blank=True)
    contactPersonEmail = models.CharField(max_length=50, blank=True)
    price_group_discounts = models.ManyToManyField('PriceGroupDiscount', blank=True)


    def __str__(self):
        return self.denomination

    def get_absolut_url(self):
        return reverse('customer_ditail_url', kwargs={'id': self.id})

    def get_update_url(self):
        return reverse('customer_update_url', kwargs={'id': self.id})

    def get_delete_url(self):
        return reverse('customer_delete_url', kwargs={'id': self.id})`
Класс для клиентов

_Поля данных:_
* denomination  - название, текстовое поле
* id  - id
* address - адрес заказчика
* index - индекс заказчика
* telephone - телефон заказчика
* contactPersonPhoneNumber  - телефон контактного лица
* contactPersonEmail - электронная почта контактного лица

_Функции:_
* __str__  - возвращает строку с данными экземпляра класса
* get_absolut_url - возвращает путь до страницы с информацией о элементе
* get_update_url - возвращает путь до страницы изменения элемента
* get_delete_url - возвращает путь до страницы удаления элемента

***

**Product**

`class Product(models.Model):
    denomination = models.CharField(max_length=150, db_index=True)
    id = models.AutoField(primary_key=True) #id==articul
    description = models.TextField(blank=True)
    box_quantity = models.IntegerField()    #количество в упаковке
    min_order_quantity = models.IntegerField()  #минимаьлное количество товара для заказа
    price_group = models.ForeignKey(PriceGroup, on_delete = models.CASCADE, blank=True)
    cost = models.DecimalField(decimal_places=2, max_digits=10) #Себестоимость
    list_price = models.DecimalField(decimal_places=2, max_digits=10) #Прейскурантная цена

    def __str__(self):
        return self.denomination

    def get_absolut_url(self):
        return reverse('product_ditail_url', kwargs={'id': self.id})

    def get_update_url(self):
        return reverse('product_update_url', kwargs={'id': self.id})

    def get_delete_url(self):
        return reverse('product_delete_url', kwargs={'id': self.id})`
Класс для товаров

_Поля данных:_
* denomination  - название, текстовое поле
* id  - id
* description - описание
* box_quantity - количество в упаковке
* min_order_quantity - минимальное количество в упаковке
* price_group   - прайс группа
* list_price - цена по каталогу

_Функции:_
* __str__  - возвращает строку с данными экземпляра класса
* get_absolut_url - возвращает путь до страницы с информацией о элементе
* get_update_url - возвращает путь до страницы изменения элемента
* get_delete_url - возвращает путь до страницы удаления элемента

***

**CommercialOffer**

`class CommercialOffer(models.Model):
    id = models.AutoField(primary_key=True) #id==articul
    creation_date = models.DateTimeField(auto_now_add=True)
    customer = models.ForeignKey(Customer, on_delete = models.CASCADE, blank=True)
    products = models.ManyToManyField('Product', blank=True)
    total = models.DecimalField(decimal_places=2, max_digits=10, blank=True, null=True)

    def __str__(self):
        return str(self.id) + ": " + self.customer.denomination

    def save(self, *args, **kwargs):
        self.total = 0
        super().save(*args, **kwargs)

    def get_absolut_url(self):
        return reverse('commercial_offer_ditail_url', kwargs={'id': self.id})

    def get_update_url(self):
        return reverse('commercial_offer_update_url', kwargs={'id': self.id})

    def get_delete_url(self):
        return reverse('commercial_offer_delete_url', kwargs={'id': self.id})`
Класс для товаров

_Поля данных:_
* id  - id
* creation_date - дата создания
* customer - заказчик
* products - список товаров КП
* total    - итоговая цена

_Функции:_
* __str__  - возвращает строку с данными экземпляра класса
* get_absolut_url - возвращает путь до страницы с информацией о элементе
* get_update_url - возвращает путь до страницы изменения элемента
* get_delete_url - возвращает путь до страницы удаления элемента

***