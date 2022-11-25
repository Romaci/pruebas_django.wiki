1. Importar en la views.py redirect de django
 
* En views.py
```python
from django.shortcuts import render, HttpResponse, redirect
```

```python
def chau_mundo(request, redirigir=0):
    if redirigir==1:
        return redirect('/')
        
    return HttpResponse(layout+"""
        <h1>CHAUCHIS</h1>
     """)
```
* En ulrs.py
```python
path('chau_mundo/<int:redirigir>', views.chau_mundo, name= "chau")
```
