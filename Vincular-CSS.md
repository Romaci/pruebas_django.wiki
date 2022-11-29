* Agregar carpeta de static en myApp
![imagen](https://user-images.githubusercontent.com/39437351/204417988-6e52ed54-a275-4acf-a343-377bee3f5d24.png)


* Agregar en templates
```html
{%load static%}
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pruebas django | {%block title%}{%endblock%}</title>
    <link rel="stylesheet" type="text/css" href="{%static 'css/styles.css'%}"/> 
</head>
```