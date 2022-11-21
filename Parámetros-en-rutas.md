* En urls.py:
`path('contacto/<str:nombre>/<str:apellido>', views.contacto, name="contacto")`

<[tipo de dato]:[nombre de parámetro]>

* En views.py
1. no opcionales
> `def contacto(request, nombre, apellido):`
    `return HttpResponse(layout+f"""<h1>Contacto {nombre} {apellido} </h1>""")`
2. opcionales
> `def contacto(request, nombre="", apellido=""):`
    `return HttpResponse(layout+f"""<h1>Contacto {nombre} {apellido} </h1>""")`