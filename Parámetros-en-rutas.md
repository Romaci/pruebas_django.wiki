* En urls.py:
`path('contacto/<str:nombre>/<str:apellido>', views.contacto, name="contacto")`

<[tipo de dato]:[nombre de parámetro]>


IMPORTANTE: El parámetro "name" del objeto path me sirve para llamar a la ruta siempre de la misma manera aunque cambie el nombre.
Ejemplo supongamos el caso en que primero tenía definida este path:
```
path('contacto/<str:nombre>/<str:apellido>', views.contacto, name="contacto")
```
y después lo cambie por:
```
path('contacto_elmonoentanga/<str:nombre>/<str:apellido>', views.contacto, name="contacto")
```
y más adelante en el tiempo espacio:
```
path('contacto_tuvieja/<str:nombre>/<str:apellido>', views.contacto, name="contacto")
```

nunca tuve que modificar nada de la lógica en:
```
def contacto(request, nombre, apellido):
    return HttpResponse(layout+f"""<h1>Contacto {nombre} {apellido} </h1>""")
```

* En views.py
1. no opcionales
> `def contacto(request, nombre, apellido):`
    `return HttpResponse(layout+f"""<h1>Contacto {nombre} {apellido} </h1>""")`
2. opcionales
> `def contacto(request, nombre="", apellido=""):`
    `return HttpResponse(layout+f"""<h1>Contacto {nombre} {apellido} </h1>""")`