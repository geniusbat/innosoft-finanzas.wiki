| Miembro del equipo | Horas | Commits | LoC | Test | Issues | Incremento
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Diego Manuel Gil Losa | 62 | 6 | 490 | 6 | 5/34/44 | Implementación del módulo de necesidades, pruebas unitarias y pruebas visuales | Implementación del módulo de necesidades, pruebas unitarias y pruebas visuales
| Javier Gutierrez Falcon | 64 | 19 | 932| 6 | 40/42/43 | Realización de la arquitectura bases de las vistas para minimizar los duplicados de código y configuración de Selenium, además de tests visuales |
| Gonzalo Lallena Alva | 70 | 26 | 1099 | 12 | 3/11/12/13/15/24/33 | Implementación del módulo de inventario (productos), así como la realización de sus pruebas unitarias y de modelo de ese módulo. Integración continua con Git Actions y despliegue continuo en Heroku.
| Gustavo Molina Aguilera | 69 | 33 | 914 | 8 | 4/6/22/23/29/37 | Módulo de administrador y usuarios así como un sistema de gestión de credenciales y login/registration de usuarios, así como pruebas de carga, automatizar la creación de imágenes de docker de la aplicación, gestión de la wiki y establecimiento de la estructura del proyecto. |
| Víctor Monteseirin Puig | 64 | 3 | 309 | 8 | 6/34/44 | Interfaz administración y pruebas unitarias y pruebas visuales de necesidad. |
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

El proceso a la hora de desarrollar el proyecto de innosoft-finanzas estaba dividido en: creación, desarrollo, testeo, Integración, revisión y opcionalmente corrección, estas fases dependen de la incidencia en la que se encuentre trabajando el desarrollador en cada momento de dicha implementación. En las funciones de creación, desarrollo y testeo, se creará una issue que seguirá unas normas explicadas más adelante y se creará una rama para dicha issue. La revisión se realiza una vez se ha subido los cambios a la rama en la que el desarrollador estaba trabajando y solicita el merge request , entonces otro miembro del equipo debe realizar la fase de revisión. A continuación, una explicación más detallada del proceso paso a paso.

#### Se comienza con la Creación de Solicitud de cambio (puede ser de feature o update o fix) 

En caso de ser de feature: Esta parte es la que da comienzo al proceso de desarrollo de una nueva función o modulo. Se comienza con informar al equipo de trabajo de que nueva función desea implementarse y ellos proceden a aceptar o rechazar dicha implementación después prosiguen con la fase. En esta fase se debe crear una issue a través de la plantilla de incidencias y siguiendo las indicaciones que se encuentran en este enlace: https://github.com/geniusbat/innosoft-finanzas/wiki/Plantillas-de-Issues. Esta solicitud de cambio se deberá trasladar a través de las distintas columnas existentes en el tablero Kanban según avance en las fases y debe comenzar en ’ To do ‘.

Creación de solicitud de cambio ( update/ ) :
Esta fase es la que da comienzo al proceso de desarrollo de un cambio. En esta fase no es obligatorio añadir una issue en caso de que no se añada ningún extra a la funcionalidad original, en caso de que se quiera realizar un incremento de funcionalidades pues se creara una issue siguiendo la plantilla anteriormente mencionada , en caso de que se realice como se planeo originalmente se tiene trabajar en la rama de dicha issue, si no se debe crear una nueva issue y su respectiva nueva rama.  Esta solicitud de cambio se deberá trasladar a través de las distintas columnas existentes en el tablero Kanban según avance en las fases y debe comenzar en ’ To do‘

Creación de solicitud de cambio ( fix/ ) :
 Si a la hora de realizar la revisión hay problemas , La persona encargada de la revisión deberá crear un issue donde le pide al desarrollador que soluciona el problema y explica dicho problema , también empieza en ‘To do ‘ del tablero Kanban.

#### Desarrollo del cambio
Cuando se inicia esta fase se debe ir al tablero Kanban donde debe seleccionar la issue de Solicitud de cambio que desea empezar a desarrollar del apartado ‘To Do’ y moverlo a ‘ In progres ‘. Tras esto es cuando se crean la rama a partir de master  o en caso de ser una update puede ser a partir de la rama de la issue original pero es recomendable en dicho caso hacer pull de master con frecuencia . Esta rama debe tener un nombre muy parecido o idéntico a la issue del que se origina. Se deberá seguir la plantilla de gestión de ramas y políticas de Merge Requests explicadas en el siguiente enlace : https://github.com/geniusbat/innosoft-finanzas/wiki/Gesti%C3%B3n-de-ramas-y-pol%C3%ADticas-de-Merge-Requests.

Ahora ya comenzaría el desarrollo comenzando por un git clone “urlRepositorio” si no disponía de del repositorio clonado en local. En caso de que si lo disponga haga un git checkout nuevarama o git switch nuevarama  y en caso de ser una rama ya existente que ya tenga en local un git pull para actualizar en local los cambios surgidos en el repositorio remoto.

Una vez realizado la implementación del código y configurado el sistema local , se procede a realizar cambios y sus susodichos commits, que deben seguir la plantilla que esta en el enlace a continuación : https://github.com/geniusbat/innosoft-finanzas/wiki/Gesti%C3%B3n-de-commits, hay que remarcar con ‘feature/’ a la hora de hacer un commit de una nueva funcionalidad , si se desea hacer un incremento de una parte ya existente hay que recalcar con ‘update/’  y en caso de ser necesario una corrección esta remarcada escribiendo:’fix/’ , en todos estos casos ,estas commits van seguidos de  una descripción clara y concisa de lo que se ha hecho. 

#### Testeo
Se crean tests unitarios , tests de modelo y con la herramienta de Selenium tests visuales (Interfaz) y con la herramienta de locust  tests de carga, la creación de tests  tienen su propia issue y rama , tanto la issue como el commit siguen las plantillas mencionadas anteriormente.

#### Integración
Cada vez que ocurría un merge en master, el que revisara la merge request más el creador de la rama se encargan de actualizar su master local 
y probar que toda la aplicación funciona.

En caso de que la aplicación no funcione, la rama master se revierte a su estado anterior y se procede a arreglar los posibles errores que hayan originado la integración.

Todo este proceso no requiere de generación de issues a menos que se vaya a encargar alguien a los dos responsables anteriormente mencionados.
Si todo funciona correctamente se procede a comprobar que se desplegó correctamente en Heroku y se da por finalizada la integración de módulos.

#### Revisión
 El desarrollador hace merge request a master. Alguien revisa la petición, en caso de que haya conflictos le pide al desarrollador que las solucione. Y una vez se realiza ya el merge se puede pasar finalmente a done la issue en el tablero Kanban.

####  Ejemplo
1) Creación de la issue desde el tablero, usando la plantilla establecida (módulo, descripción, etiquetas important, optional...) y le asigna como mínimo la etiqueta "to do".

2) El desarrollador asignado a la issue crea la rama y empieza a trabajar, mueve la issue a la sección "in progress" y actualiza la etiqueta de la issue a "in progress".

3) Conforme el desarrollador trabaje realiza los commits con la plantilla establecida (feature, update o fix y mensaje del commit).

4) Cuando el desarrollador ha terminado, realiza las pruebas automatizadas y se asegura que el código funciona además  se comprueba que el build del git actions se ejecuta correctamente sin errores.

5) El desarrollador hace merge request a master.

6) Alguien revisa la petición, en caso de conflictos le pide al desarrollador que las solucione.

7) Se realiza el merge y se asegura que no falla la rama master, comprobando con tests automatizados y mirando si se desplegó en Heroku.


###  Entorno de Desarrollo
#### Ubuntu

Algunos miembros del equipo han optado por usar una instalación de Ubuntu en una partición del disco duro. Los demás han empleado una máquina virtual a través del hipervisor Oracle VM VirtualBox. Para un desempeño adecuado de la máquina virtual se recomienda asignar al menos 6GB de memoria RAM y crear una unidad de almacenamiento de tamaño fijo de 20GB.

La versión de Ubuntu Desktop empleada es 20.04.3 LTS.

El entorno de desarrollo utilizado es PyCharm en su versión 2021.3.1. Para ejecutarlo, después de descargarlo nos movemos a la ubicación del archivo bin y ejecutamos el comando 

```
./pycharm.sh
```

Para poder obtener acceso a PyCharm Proffesional nos hemos registrado en JetBrains utilizando nuestras direcciones de correo de la universidad de Sevilla.

Estando en la carpeta donde queremos que esté nuestro repositorio local ejecutamos git clone https://github.com/geniusbat/innosoft-finanzas.git

En PyCharm, vamos a File -> Open y elegimos el directorio "innosoft-finanzas/innosoftFinanzas"

En PyCharm, accedemos a Run/Debug Configurations, debemos tener configurada la ejecución del sistema de la siguiente forma:

- Environment variables: PYTHONUNBUFFERED=1;DJANGO_SETTINGS_MODULE=innosoftFinanzas.settings
- Python interpreter: Project Default (Python 3.8 (innosoftFinanzas)) ../innosoft-finanzas/innosoftFinanzas/venv/bin/python (o bien podemos seleccionar una instalación que tengamos en nuestra máquina de python 3.8)

Con un terminal en /innosoft-finanzas/innosoftFinanzas instalamos las dependencias del sistema:

```
python -m pip install --upgrade pip

pip install -r requirements.txt
```
A continuación ejecutamos las migraciones

```
./manage.py makemigrations
```
Ejecutamos el proyecto con el botón verde de play de la barra superior

#### Ejecutar los tests unitarios y visuales

Instalamos Selenium para ejecutar los tests

```
pip install selenium
```

Instalamos Chromedriver

```
sudo apt install chromium-browser chromium-chromedriver
```

Para ejecutar los tests ejecutamos el comando 

```
./manage.py test
```

Para ejecutar los tests de un módulo concreto: 

```
./manage.py test nombre_del_módulo
```

Para ejecutar los tests visuales ejecutamos 

```
./manage.py seleniumTests
```

#### Desplegar en Docker

Para crear la imagen de la aplicación se hace

```
docker-compose build
```

Para correr la imagen creada

```
docker-compose up
```

Ahora podremos acceder a la web en el navegador con la url "localhost:8000".

#### Ejecutar los tests de carga

Para lanzar los tests de carga ejecutamos

```
locust --headless --users A --spawn-rate X -H "http://127.0.0.1:8000/"
```

Donde A son los usuarios y X el ratio de generación de usuarios.

A veces dará error 500 en handleLogin o handleRegistration. Esto es normal, ya que no puedes logearte con un usuario no existente o registrar un usuario ya registrado (estas pruebas se han mantenido así ya que siguen resultando carga para el servidor".

#### Configurar el entorno de desarrollo en Windows

Algunos miembros del equipo han configurado el proyecto en windows, el proceso es similar: se instala PyCharm, se hace git clone del repositorio en la carpeta donde lo queramos tener, se abre la carpeta del proyecto en PyCharm, se configura la ejecución del sistema con Python 3.8, se ejecuta

```
./manage.py makemigrations
```

Se ejecuta el proyecto a través de la interfaz de PyCharm, y se accede a la aplicación en el navegador.

Para correr los tests visuales, instalamos Chromedriver en nuestra máquina. A continuación, accedemos a los ficheros donde están definidos los tests, es decir, testsVisualesInventario.py y testsVisualesNecesidad.py y sustituir la línea

```
self.driver = webdriver.Chrome(options=options) 
```
por

```
self.driver = webdriver.Chrome(executable_path=r"ruta",options=options)
```

donde ruta es la ubicación del ejecutable de Chromedriver en nuestra máquina.

En Windows no se han lanzado los tests de carga ni se ha desplegado en Docker.

###  Ejercicio de Propuesta de Cambio
Una propuesta muy interesante sería crear un módulo de sugerencias, con el cual los participantes y usuarios pueden realizar peticiones de mejora además de permitir a los usuarios reportar errores.

#### 1. Creación de la issue
En primer lugar se procede a la creación de una tarea según la [plantilla de issues](https://github.com/geniusbat/innosoft-finanzas/wiki/Plantillas-de-Issues) del proyecto, generando una issue que como título tenga "Creación del módulo de sugerencias", y como descripción una descripción detallada sobre las funcionalidades que debe tener esta tarea. Esta issue estará inicialmente en la tarjeta "To Do", con la misma etiqueta colocada en la issue.

#### 2. Asignación de la issue
En el momento en el que un desarrollador se quede libre, se asignará dicha tarea para realizarla, o también podría asignarse desde un primer momento en caso de que dicho desarrollador ya estuviera libre en el momento de crear la tarea o previamente se hubiera acordado verbalmente en una reunión que este desarrollador sería quien implementase dicha funcionalidad. Una vez que la tarea se encuentre asignada, este desarrollador debe crear una nueva rama destinada a la realización de esta tarea.

#### 3. Clonación del repositorio y acceso a rama
En el momento en el que se comienza a realizar la tarea, además de pasar la issue a "In progress" y eliminando la etiqueta "to do" de la tarea añadiendo posteriormente la etiqueta "in progress", el desarrollador deberá clonarse el repositorio en su sistema en caso que no lo posea ya realizando el siguiente comando en la localización donde se desee alojar el repositorio local:

```
git clone https://github.com/geniusbat/innosoft-finanzas.git innosoft-finanzas
```

De esta forma tendremos el repositorio en una carpeta llamada "innosoft-finanzas". Una vez realizado esto, entramos en el directorio y ejecutamos el siguiente comando para cambiar de rama:

```
git checkout nombreRama
```

Con esto ya estaremos en la rama correcta para implementar el cambio

#### 4. Implementación
Para la implementación usaremos el entorno virtual que viene clonado desde el repositorio, en nuestro caso, al usar pycharm, nos crea un entorno virtual desde cero de forma automática, ambas opciones son válidas.

Una vez nos encontremos usando el entorno virtual de python se procederá a la implementación de la funcionalidad. Esta implementación requerirá de nuevos modelos para las sugerencias y reportes de errores dentro de la base de datos, nuevas funciones y vistas. Durante la implementación se realizarán pruebas informales para comprobar que el código que se está generando es correcto y no genera fallos en la aplicación.

Para poder hacer las pruebas informales y comprobar el funcionamiento de la implementación deberemos realizar una migración previa o cada vez que hagamos un cambio en los modelos con estos comandos:

```
python manage.py makemigrations
python manage.py migrate
```

Crear un super usuario en caso de que no exista uno ya con el comando:

```
python manage.py createsuperuser
```

Tras realizar estas operaciones, podremos desplegar en local con el siguiente comando:

```
python manage.py runserver
```

#### 5. Tests automáticos de la funcionalidad
Una vez se finalice la funcionalidad a implementar se crearan tests unitarios para el nuevo módulo. En este caso, también se añadirán vistas, por lo que también se deben realizar tests visuales de Selenium para cubrir el CRUD de la nueva funcionalidad.

Una vez implementados los nuevos tests, comprobaremos que funcionan todos ejecutando el siguiente comando:

```
python manage.py test sugerencias seleniumTests
```

#### 6. Commit y push de la implementación
Una vez implementado el cambio, deberemos hacer commit a la rama actual en la que nos encontramos. En este caso en el que hemos añadido nuevos ficheros en la aplicación, requeriremos añadir al stage primeramente para que estos ficheros se incluyan en el commit ejecutando el siguiente comando:

```
git add .
```

Una vez se añaden todos los ficheros, realizamos un commit, siguiendo las indicaciones de la [gestión de commits](https://github.com/geniusbat/innosoft-finanzas/wiki/Gesti%C3%B3n-de-commits) del proyecto, ejecutando el siguiente comando:

```
git commit -m "Añadida la opción 'Feature/Creación del módulo de sugerencias"
```

Con ello ya tendremos el mensaje de commit siguiendo la plantilla establecida, y tras esto haremos simplemente un push:

```
git push
```

#### 7. Pull request a master
Para la integración del cambio con el resto de los miembros del grupo, se deberán subir los cambios a la rama master, creando previamente un pull request. Antes de realizar la pull request, se debe comprobar que el commit realizado a la rama realiza un build de forma correcta, en caso contrario se deberá solucionar el problema antes de hacer merge a master. Cumplido esto, desde github solicitaremos una nueva pull request de los cambios realizados en la rama anteriormente usada con destino master.

Una vez creado el pull request, se debe pedir a algún desarrollador que revise y acepte los cambios. Una vez hecho esto, y aceptada la pull request, se volverá a realizar la comprobación mediante integración continua, haciendo esta vez un deploy, desplegando a heroku y el build, esta vez en rama master. Si algo falla se deberá volver atrás y solucionar el problema antes de volver a solicitar un nuevo merge a master.

#### 8. Finalización de la issue
Una vez se encuentre toda la funcionalidad integrada en master y funcional en heroku, se pasará la issue a "Finished", poniendo además la etiqueta "done" en dicha issue, quitando previamente la etiqueta "in progress".

###  Conclusiones
El trabajo, a pesar de no alcanzar el nivel que habríamos deseado, nos ha servido para aprender y aplicar las lecciones teóricas de la asignatura, además de haber tenido un buen desarrollo teniendo en cuenta el tiempo disponible.

También cabría destacar la capacidad de colaboración de nuestro equipo. Siempre que surgía alguna duda o problema, se ha recurrido a la comunicación para su resolución, haciéndolo todo mucho más manejable. Por ello, pensamos que se ha realizado una buena labor en general durante el tiempo de trabajo del grupo y que se han mejorado las soft-skills.