* En settings.py 
debo incluir en la Lista de Installed apps la app propia donde vos a contener todas las templates (en este caso "prueba")
|_carpera raiz
  |_app 1
  |_app 2
  |_app ...
  |_app n
  |_config_general     
  |_db.sqlite3
  |_manage.py    

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'prueba'
]
```

* En views.py 
```python
from django.shortcuts import render, HttpResponse, redirect
```
```python
def index(request):
    return render(request,'index.html')
```
* En index.html
```html
{% extends 'layout.html' %}
{%block title%}Inicio{%endblock%}

{% block content %}
<h1>Inicio</h1>
{% endblock %}

`{% block content %}`
`<h1>Inicio</h1>`
`{% endblock %}`
```
*En layout.html 
```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pruebas django | {%block title%}{%endblock%}</title>
</head>
<body>
    <h1> Sitio prueba </h1>
    <ul>
        <li>
            <a href="/">Inicio</a>
        </li>
        <li>
            <a href="/hola_mundo">Hola</a>
        </li>
        <li>
            <a href="/chau_mundo">chau</a>
        </li>
        <li>
            <a href="/contacto">contacto</a>
        </li>
    </ul>
    <div>
        {% block content %}

        {% endblock %}

    </div>
</body>
</html>
```
