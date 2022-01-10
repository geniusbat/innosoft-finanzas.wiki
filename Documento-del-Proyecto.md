Falta "Indicadores del Proyecto"

##  Resumen Ejecutivo

###  Descripción del Sistema
El sistema se llama "innosoft-finanzas" en una aplicación web desarrollada con Django con el objetivo de ayudar los diferentes procesos de gestión de inventario del comité de finanzas para las jornadas Innosoft.

Está dividido en diferentes módulos, cada uno destinado a una funcionalidad: 

####  Administrador: 
Da herramientas a los administradores del sistema, principalmente sirve para gestionar los usuarios.

####  Usuarios: 
Establece los modelos de usuarios, además de permitir el registro, login y credenciales a través de cookies.

```
class Roles(models.TextChoices):
        NA = "NA","NADA"
        MB = "MB","MIEMBRO"
        CD = "CD","COORDINADOR"
        PR = "PR","PROFESOR"
        SU = "SU","SUPERUSER"

class Usuario(models.Model):
    rol = models.CharField(choices=Roles.choices,default=Roles.NA.name,max_length=2)
    uvus = models.CharField(max_length=10)
    passwordHash = models.IntegerField()

    def __str__(self):
        return self.uvus
```
Se hace uso del enum "Roles" para definir los diferentes roles posibles en usuarios de la aplicación. NA es un usuario no registrado, MB es un miembro del equipo de Innosoft, CD es un coordinador o presidente, PR es el profesor que lidera las jornadas y SU son los administradores del sistema (alumnos y profesores con mayor acceso a la aplicación).

####  Inventario: 
Establece los modelos de productos, además de permitir la gestión de la base de datos para añadir, modificar y eliminar productos.
```
class Categoria(models.Model):
    categoria = models.CharField(max_length=70)

class Producto(models.Model):
    nombre= models.CharField(max_length=80)
    categoria = models.ForeignKey(Categoria, related_name='categorias', on_delete=models.CASCADE)
    unidades = models.IntegerField()
    valorMonetario = models.FloatField()
    descripcion = models.TextField()

    def __str__(self):
        return self.nombre
```
Se permite la creación de categorías de productos para así dejar que los encargados tengan mayor capacidad de decisión y personalización.

####  Necesidades:
Establece los modelos de necesidades, además de permitir la gestión de la base de datos para añadir, modificar y necesidades.
*Las necesidades son "necesidades" de productos, emitidas por otros comités, indicando que ese producto se requiere en inventario.
```
class Comite(models.Model):
    comite = models.CharField(max_length=70, unique=True)

class Necesidad(models.Model):
    nombre= models.CharField(max_length=80)
    cantidadNecesitada= models.IntegerField()
    comite= models.ForeignKey(Comite, on_delete=models.CASCADE)
    descripcion = models.TextField()

    def __str__(self):
        return self.nombre
```
Se permite la creación de nuevos comités (como ejemplo, en las jornadas Innosoft de 2021-2022 se creó el comité COVID y virtualización).
####  SeleniumTests: 
Establece los diferentes tests visuales para todos los módulos de la aplicación.



####  Templates: 
Las templates se almacenan en una carpeta llamada "Templates" en root. Dentro, habrá una carpeta para cada módulo, donde se guardarán los htmls que las vistas usarán. En "Templates" hay una carpeta llamada "base", que establece las templates básicas de las cuales las demás heredarán (para así reducir la duplicidad de código). 
La template "base.html"
```
<!DOCTYPE html>
<html>
<head>
    <link type="text/css" rel="stylesheet"
         href="https://unpkg.com/bootstrap/dist/css/bootstrap.min.css" />
    <link type="text/css" rel="stylesheet"
         href="https://unpkg.com/bootstrap-vue@latest/dist/bootstrap-vue.css" />
    <script src="https://code.jquery.com/jquery-3.6.0.min.js" integrity="sha256-/xUj+3OJU5yExlq6GSYGSHk7tPXikynS7ogEvDej/m4=" crossorigin="anonymous"></script>
    <!-- <script src="https://use.fontawesome.com/f89af62674.js"></script> -->
    {% block head %}
        <title>Base</title>
    {% endblock head %}
</head>
<body style="background: linear-gradient(200deg, rgba(40,162,167,0.9136029411764706) 0%, rgba(214,237,238,1) 50%, rgba(255,255,255,1) 100%);">

    {% block navBar %}
        {% include "baseTemplates/navBar.html" %}
    {% endblock navBar %}

    {% block header %}
        <h1>Base template!</h1>
    {% endblock header %}

    <div class="container-fluid">
    {% block content %}
        <p>You should fill this template with something!</p>
        <a>It's alright if you dont</a>
    {% endblock content %}
    </div>

</body>
</html>
```
Tiene los bloques: Header, Head y content.

Como ejemplo, esta es la "index.html" de administrador usando la template anterior:
```

{% extends "baseTemplates/base.html" %}

{% block head %}
    <title>Admin</title>
    <link type="text/css" rel="stylesheet"
         href="https://unpkg.com/bootstrap/dist/css/bootstrap.min.css" />
    <link type="text/css" rel="stylesheet"
         href="https://unpkg.com/bootstrap-vue@latest/dist/bootstrap-vue.css" />
    <script src="https://code.jquery.com/jquery-3.6.0.min.js" integrity="sha256-/xUj+3OJU5yExlq6GSYGSHk7tPXikynS7ogEvDej/m4=" crossorigin="anonymous"></script>
    <!-- <script src="https://use.fontawesome.com/f89af62674.js"></script> -->
{% endblock head %}

{% block header %}
        <h1 class="text-center">Esta es la página de administracion</h1><br>
{% endblock header %}

{% block navBar %}
    {% include "baseTemplates/navBar.html" %}
{% endblock navBar %}

{% block content %}
    <table id="tablaAdmin" class="table table-sm table-striped table-bordered table-hover nowrap">
        <thead>
            <tr>
                <th> <a href="{% url 'adminUsuarios'%}">Adminstrar usuarios</a></th>
                <th><a href="{% url 'productos'%}">Adminstrar productos</a></th>
                <th><a href="{% url 'necesidades'%}">Adminstrar necesidades</a></th>
                <th><a href="{% url 'productos'%}">Adminstrar sugerencias</a></th>
            </tr>
        </thead>
    </table>

    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    <script
		src="https://cdn.jsdelivr.net/npm/popper.js@1.16.0/dist/umd/popper.min.js"
		integrity="sha384-Q6E9RHvbIyZFJoft+2mJbHaEWldlvI9IOYy5n3zV9zzTtmI3UksdQRVvoxMfooAo"
		crossorigin="anonymous"></script>
{% endblock content %}

{% block footer %}
    {% include "baseTemplates/footer.html" %}
{% endblock footer %}
```


####  Tests: 
Los tests unitarios y CRUD se localizan en cada módulo al que están relacionados. Los tests visuales, realizados a través de Selenium, se encuentran en su propio módulo, las pruebas de carga se encuentra en "locustfile.py" en root.




###  Visión Global del Proceso de Desarrollo

###  Entorno de Desarrollo

###  Ejercicio de Propuesta de Cambio
Una propuesta muy interesante sería crear un módulo de sugerencias, con el cual los participantes y usuarios pueden realizar peticiones de mejora además de reportar errores.
También resultaría interesante poder automatizar la eliminación de necesidades cuando productos relacionados a la necesidad entraran en la base de datos.

###  Conclusiones
El trabajo, a pesar de no alcanzar el nivel que habríamos deseado, nos ha servido para aprender y aplicar las lecciones teóricas de la asignatura, además de haber tenido un buen desarrollo teniendo en cuenta el tiempo disponible.

También cabría destacar la capacidad de colaboración de nuestro equipo. Siempre que surgía alguna duda o problema, se ha recurrido a la comunicación para su resolución, haciéndolo todo mucho más manejable. Por ello, pensamos que se ha realizado una buena labor en general durante el tiempo de trabajo del grupo y que se han mejorado las soft-skills.