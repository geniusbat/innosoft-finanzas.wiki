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

####  Inventario: 
Establece los modelos de productos, además de permitir la gestión de la base de datos para añadir, modificar y eliminar productos.

####  Necesidades:
Establece los modelos de necesidades, además de permitir la gestión de la base de datos para añadir, modificar y necesidades.
####  SeleniumTests: 
Establece los diferentes tests visuales para todos los módulos de la aplicación.


*Las necesidades son "necesidades" de productos, emitidas por otros comités, indicando que ese producto se requiere en inventario.


Templates: Las templates se almacenan en una carpeta llamada "Templates" en root. Dentro, habrá una carpeta para cada módulo, donde se guardarán los htmls que las vistas usarán. En "Templates" hay una carpeta llamada "base", que establece las templates básicas de las cuales las demás heredarán (para así reducir la duplicidad de código). Las interfaz se implementó en 


Tests: Los tests unitarios y CRUD se localizan en cada módulo al que están relacionados. Los tests visuales, realizados a través de Selenium, se encuentran en su propio módulo, las pruebas de carga se encuentra en "locustfile.py" en root.




###  Visión Global del Proceso de Desarrollo

###  Entorno de Desarrollo

###  Ejercicio de Propuesta de Cambio

###  Conclusiones
El trabajo, a pesar de no alcanzar el nivel que habríamos deseado, nos ha servido para aprender y aplicar las lecciones teóricas de la asignatura, además de haber tenido un buen desarrollo teniendo en cuenta el tiempo disponible.