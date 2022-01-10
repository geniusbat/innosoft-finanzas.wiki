| Miembro del equipo | Horas | Commits | LoC | Test | Issues | Incremento
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Diego Manuel Gil Losa | 62 | 6 | 490 | 6 | 5/34/44 | Implementación del módulo de necesidades, pruebas unitarias y pruebas visuales | Implementación del módulo de necesidades, pruebas unitarias y pruebas visuales
| Javier Gutierrez Falcon | 64 | 19 | 932| 6 | 40/42/43 | Realización de la arquitectura bases de las vistas para minimizar los duplicados de código y configuración de Selenium, además de tests visuales |
| Gonzalo Lallena Alva | 70 | 26 | 1099 | 12 | 3/11/12/13/15/24/33 | Implementación del módulo de inventario (productos), así como la realización de sus pruebas unitarias y de modelo de ese módulo. Integración continua con Git Actions y despliegue continuo en Heroku.
| Gustavo Molina Aguilera | 69 | 33 | 914 | 8 | 4/6/22/23/29/37 | Módulo de administrador y usuarios así como un sistema de gestión de credenciales y login/registration de usuarios, así como pruebas de carga, automatizar la creación de imágenes de docker de la aplicación, gestión de la wiki y establecimiento de la estructura del proyecto. |
| Víctor Monteseirin Puig | 64 | 3 | 309 | 8 | 6/34/44 | Desc |
| **TOTAL** | 325 | 87 | 3744 | 40 | 22 | N/A |

##  Resumen Ejecutivo

Nuestro proyecto se llama innosoft-finanzas y hemos desarrollado una app para la gestión de las finanzas de las jornadas. Incluyendo: gestión de usuarios, productos y necesidades.

Con todo se espera proveer de un sistema en el cual los miembros de los diferentes comités pudieran dejar por aquello que fueran necesitando durante la preparación y el transcurso de las jornadas. Y una adquiridos los productos pedidos, dejarlos descritos e incluidos en la base de datos del sistema para en el futuro poder analizar esos datos y sacar un balance económico de las jornadas.

Para llevar a cabo la implementación del sistema hemos usado el sistema operativo Ubuntu o Windows, entorno de desarrollo Visual Studio o PyCharm a elección del desarrollador, para el despliegue Docker, para el despliegue en la nube Heroku y entre otras cosas para la gestión de la base de datos SQLite. Toda la implementación ha sido testeada con prueba unitarias, de modelo, de carga y visuales (haciendo uso de selenium). Además se han hecho pruebas manuales de casos de errores comunes, que por nuestra experiencia pasada conocíamos. Unos ejemplos de estas pruebas manuales serían: comprobación del correcto funcionamiento del navbar, errores en los botones debido al comportamiento responsive de DataTable, o la comprobación exhaustiva final de todos los enlaces de la aplicación para prevenir a la una redirección indeseada por copiar y pegar.

El proyecto ha ido evolucionando con el tiempo, en las primeras reuniones se pensó que funcionalidad podría ser útil crear para las jornadas y se pensó en un sistema de facturas para las compras realizadas durante las jornadas. Al ser dos miembros del grupo parte del equipo de finanzas de las jornadas, esta idea inicial evolucionó a registro de los productos de las jornadas, con la idea de tener un inventario que incluso pase de año en año para poder reutilizar materiales, o para simplemente poder hacer un balance final de cuantos productos se han obtenido y cual ha sido su coste.

Tras esto fuimos pensando en como añadir más funcionales al sistema que lo enriquecieran, como un buen sistema de gestión de usuario, o la inclusión de una funcionalidad de necesidades para que el equipo financiero pudiera tener control de aquello que se necesita, y una vez adquirido por parte de este equipo o por parte de otro, registrarlo en el inventario.

También se pensó en añadir una funcionalidad de sugerencias en la cual cualquier usuario registrado, podría transmitir problemas encontrados o nuevas sugerencias para mejoras del sistema o para la rápida corrección de errores.
Aunque finalmente esta parte no se pudo realizar y el sistema finalmente decidido contiene, la gestión de usuarios, productos (inventario) y necesidades.

Para la gestión del proyecto hemos utilizado GitHub, Con una estrategia de commits [Gestión de Issues](https://github.com/geniusbat/innosoft-finanzas/wiki/Plantillas-de-Issues), basado en las buenas prácticas aprendidas en clase, estrategia de gestión de las diferentes incidencias o issue que se han creado durante el desarrollo del sistema [Gestión de Commits](https://github.com/geniusbat/innosoft-finanzas/wiki/Gesti%C3%B3n-de-commits), una gestión de rama y los merge request a la rama master (considerada rama ‘release’ del proyecto) [Gestión de Ramas y MRs](https://github.com/geniusbat/innosoft-finanzas/wiki/Gesti%C3%B3n-de-ramas-y-pol%C3%ADticas-de-Merge-Requests),  y la creación del diario del equipo del proyecto [Diario del Equipo](https://github.com/geniusbat/innosoft-finanzas/wiki/Diario-del-Equipo), de se han ido añadiendo las reuniones formales que hemos ido realizando durante el desarrollo del proyecto.

Además hemos hecho uso de Git Actions para la integración continua, incluyendo dos apartados: 

* Build: para asegurar la correcta construcción, migración y testeo de la aplicación.
* Deploy: para el despliegue de la misma en Heroku. Este último solo se realiza cuando se sube un incremento (completo) a la rama master.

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
Sistema Operativo: Ubuntu Desktop en su versión 20.04.3 LTS.

Entorno de desarrollo: PyCharm en su version 2021.3.1. Para Ejecutarlo nos movemos a la ubicación del archivo bin y ejecutamos ./pycharm.sh

Estando en la carpeta donde queremos que esté nuestro repositorio local ejecutamos git clone https://github.com/geniusbat/innosoft-finanzas.git

En PyCharm, vamos a File -> Open y elegimos el directorio "innosoft-finanzas/innosoftFinanzas"

En PyCharm, accedemos a Run/Debug Configurations, debemos tener configurada la ejecución del sistema de la siguiente forma: 

Environment variables: PYTHONUNBUFFERED=1;DJANGO_SETTINGS_MODULE=innosoftFinanzas.settings
Python interpreter: Project Default (Python 3.8 (innosoftFinanzas)) ../innosoft-finanzas/innosoftFinanzas/venv/bin/python
(o bien podemos seleccionar una instalación que tengamos en nuestra máquina de python 3.8)

Con un terminal en /innosoft-finanzas/innosoftFinanzas: ./manage.py makemigrations

Ejecutar el proyecto con el botón de la barra superior

Para ejecutar los tests: ./manage.py test

Para ejecutar los tests de un módulo concreto: ./manage.py test nombre_del_modulo

Para ejecutar los tests visuales: ./manage.py seleniumTests

Para crear la imagen de la aplicación se hace: docker-compose build

Para correr la imagen creada: docker-compose up

Ahora podremos acceder a la web desde "localhost:8000".

Para realizar los tests de carga: locust --headless --users A --spawn-rate X -H "http://127.0.0.1:8000/"

Donde A son los usuarios y X el ratio de generación de usuarios.

Nota: A veces dará error 500 en handleLogin o handleRegistration. Esto es normal, ya que no puedes logearte con un usuario no existente o registrar un usuario ya registrado (estas pruebas se han mantenido así ya que siguen resultando carga para el servidor".

###  Ejercicio de Propuesta de Cambio
Una propuesta muy interesante sería crear un módulo de sugerencias, con el cual los participantes y usuarios pueden realizar peticiones de mejora además de reportar errores.
También resultaría interesante poder automatizar la eliminación de necesidades cuando productos relacionados a la necesidad entraran en la base de datos.

###  Conclusiones
El trabajo, a pesar de no alcanzar el nivel que habríamos deseado, nos ha servido para aprender y aplicar las lecciones teóricas de la asignatura, además de haber tenido un buen desarrollo teniendo en cuenta el tiempo disponible.

También cabría destacar la capacidad de colaboración de nuestro equipo. Siempre que surgía alguna duda o problema, se ha recurrido a la comunicación para su resolución, haciéndolo todo mucho más manejable. Por ello, pensamos que se ha realizado una buena labor en general durante el tiempo de trabajo del grupo y que se han mejorado las soft-skills.