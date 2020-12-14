## Импортируемые библиотеки/модули/функции:

`from django.shortcuts import redirect` - функция для перенаправления на другие страницы

***

## Классы:

**ObjectsDetailMixin**

`class ObjectsDetailMixin:

    model = None
    template = None

    def get(self, request, id):
        obj = get_object_or_404(self.model, id=id)
        return render(request, self.template, context={self.model.__name__.lower():obj, 'admin_object': obj, 'detail':True})`
Реализует общее поведение функций, которые отображают данные о конкретном элементе

_Поля данных:_
* model  - название модели элемента, данные о котором будут показаны
* template  - URL

_Методы класса:_
* get - Реализует общее поведение функций, которые отображают данные о конкретном элементе

***

**ObjectCreateMixin**

`class ObjectCreateMixin:

    form_model = None
    template  = None

    def get(self, request):
        form = self.form_model()
        return render(request, self.template, context={'form': form})

    def post(self, request):
        bound_form = self.form_model(request.POST)

        if bound_form.is_valid():
            new_obj = bound_form.save()
            return redirect(new_obj.get_absolut_url())
        else:
            return render (request, self.template, context={'form': bound_form})`
Реализует общее поведение функций, которые создают новый элемент

_Поля данных:_
* form_model - название формы модели элемента, который создаем
* template  - URL

_Методы класса:_
* get - функция запроса. На получение страницы.
* post - функция для обработки введенных данных

***

**ObjectUpdateMixin**

`class ObjectUpdateMixin:
    model = None
    model_form = None
    template = None

    def get(self, request, id):
        obj = self.model.objects.get(id=id)
        bound_form = self.model_form(instance=obj)
        return render(request, self.template, context={'form': bound_form, self.model.__name__.lower(): obj})

    def post(self, request, id):
        obj = self.model.objects.get(id=id)
        bound_form = self.model_form(request.POST, instance=obj)

        if bound_form.is_valid():
            new_obj = bound_form.save()
            return redirect(new_obj.get_absolut_url())
        return render(request, self.template, context={'form': bound_form, self.model.__name__.lower(): obj})`
Реализует общее поведение функций, которые изменяют элемент

_Поля данных:_
* model - название модели элемента, который изменяем
* form_model - название формы модели элемента, который изменяем
* template  - URL

_Методы класса:_
* get - функция запроса. На получение страницы.
* post - функция для обработки введенных данных

***

**ObjectDeleteMixin**

`class ObjectDeleteMixin:
    model = None
    template = None
    redirect_url = None

    def get(self, request, id):
        obj = self.model.objects.get(id=id)
        return render(request, self.template, context={self.model.__name__.lower(): obj})

    def post(self, request, id):
        obj = self.model.objects.get(id=id)
        obj.delete()
        return redirect(reverse(self.redirect_url))`
Реализует общее поведение функций, которые удаляют элемент

_Поля данных:_
* model - название модели элемента, который изменяем
* redirect_url - url на который перенаправляем после удаления
* template  - URL

_Методы класса:_
* get - функция запроса. На получение страницы.
* post - функция для обработки введенных данных

***