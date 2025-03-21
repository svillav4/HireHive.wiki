# Filtro de precio
Permite a los usuarios filtrar los servicios disponibles por el precio, facilitando la búsqueda según su presupuesto.

**Ubicación del código:** `services/views.py` -> A partir de la línea 11

>[!NOTE]
>Parte del código especifica del filtro, ver en la ubicación en el código completo

```python
    def get(self, request):
        search = request.GET.get('search', '').strip()  # Get search query
        services = Service.objects.all()

        # Filter services by price range
        price_filter = request.GET.get('price_filter')
        if price_filter == 'basic':
            services = services.filter(price__lte=100)
        elif price_filter == 'midrange':
            services = services.filter(price__gte=100, price__lte=400)
        elif price_filter == 'highend':
            services = services.filter(price__gte=400)

        context = {
            'services': services,
            'search': search,
            'categories': categories,
            'price_filter': price_filter,
            'category_filter': category_filter,
        }
        return render(request, self.template_name, context)
```

# Filtro de categoría
Los servicios se pueden clasificar por categorías predefinidas (por ejemplo: Development & IT, Design & Creative). El usuario puede seleccionar una categoría para visualizar únicamente los servicios que se ajusten a estas.

>[!NOTE]
>Parte del código especifica del filtro, ver en la ubicación en el código completo

```python
    def get(self, request):
        search = request.GET.get('search', '').strip()  # Get search query
        services = Service.objects.all()

        # Filter services by category
        category_filter = request.GET.get('category_filter')
        if category_filter and category_filter != 'all':
            try:
                category_filter = int(category_filter)
                services = services.filter(category=category_filter)
            except ValueError:
                category_filter = None

        categories = Category.objects.all()

        context = {
            'services': services,
            'search': search,
            'categories': categories,
            'price_filter': price_filter,
            'category_filter': category_filter,
        }
        return render(request, self.template_name, context)
```


# Buscar servicio por nombre
Permite a los usuarios realizar búsquedas directas escribiendo el nombre del servicio deseado en un campo de búsqueda.

**Ubicación del código:** `services/views.py` -> A partir de la línea 11

>[!NOTE]
>Parte del código especifica del filtro, ver en la ubicación en el código completo

```python
    def get(self, request):
        search = request.GET.get('search', '').strip()  # Get search query
        services = Service.objects.all()

        if search:
            services = Service.objects.filter(
                Q(title__icontains=search) | Q(description__icontains=search)
            ).distinct()

        context = {
            'services': services,
            'search': search,
            'categories': categories,
            'price_filter': price_filter,
            'category_filter': category_filter,
        }
        return render(request, self.template_name, context)
```


# Subida de imágenes
Los freelancers pueden subir una imagen relacionada con el servicio al momento de crear o editar su publicación.

**Ubicación del código:** `accounts/models.py` -> A partir de la línea 6

**Ubicación del código:** `services/models.py` -> A partir de la línea 12

>[!NOTE]
>Parte del código especifica del filtro, ver en la ubicación en el código completo

- Account
```python
class User(AbstractUser):
    image = models.ImageField(upload_to='images', blank=True, null=True, default='default-avatar.jpg')
    is_freelancer = models.BooleanField(default=False)
    
    def __str__(self):
        return self.username
```

- Service
```python
class Service(models.Model):
    title = models.CharField(max_length=100)
    description = models.TextField()
    category = models.ForeignKey(Category, on_delete=models.CASCADE)
    freelancer = models.ForeignKey(Freelancer, on_delete=models.CASCADE)
    image = models.ImageField(upload_to='images', blank=True, default='default-service.jpg')
    price = models.IntegerField()
    rating = models.FloatField(default=0)
    delivery_time = models.IntegerField()
    
    def __str__(self):
        return self.title
```