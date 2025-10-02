# Pruebas en aplicaciones Android

* [Niveles de prueba](#niveles-de-prueba)
* [Nomenclatura y organización de las clases de prueba](#nomenclatura-y-organización-de-las-clases-de-prueba)

## Niveles de prueba

Los niveles de prueba a aplicar son los siguientes:

-   Pruebas unitarias. Estas pruebas verifican el comportamiento de
    clases de manera aislada, usando para ello el framework JUnit y, en
    caso de ser necesario, las librerías Mockito y/o
    Robolectric.
-   Pruebas de integración. Estas pruebas verifican la interacción entre
    clases. Se llevarán a cabo usando el framework JUnit y las librerías
    Mockito y/o Robolectric si fuesen necesarias.
-   Pruebas de interfaz de usuario (UI Tests). Estas pruebas se pueden
    ver cómo el nivel más avanzado de las pruebas de integración, cuando
    se prueba la funcionalidad de todos los componentes de la aplicación
    de manera conjunta. Se llevarán a cabo usando el framework Espresso
    sobre JUnit.
-   Pruebas de aceptación. Son las pruebas llevadas a cabo por el
    Product Owner durante el Sprint Review para comprobar si las
    historias de usuario elegidas para el Sprint se han implementado
    correctamente. Se ejecutarán de forma manual en el propio
    dispositivo del Product Owner u otro que se le proporcione. Las
    pruebas a realizar deberán definirse durante el Sprint Planning Meeting I.

## Nomenclatura y organización de las clases de prueba

Las clases de prueba correspondientes a pruebas unitarias:

-   Se almacenan en el directorio `test`.
-   Se denominan`<NombreClase>Test.java` donde `<NombreClase>` es el
    nombre de la clase bajo prueba.
-   Se definen en un paquete de igual nombre que el paquete donde se encuentra la clase bajo prueba.

Las clases de prueba correspondientes a pruebas de integración:

-   Se almacenan en el directorio `test`.
-   Se denominan `<NombreClase>ITest.java` donde `<NombreClase>` es el nombre de la clase bajo prueba principal (en el sentido de que es ella quién usa al resto de clases de la prueba, por ejemplo, si se prueba la interaccción entre una clase de negocio y una clase DAO, la clase principal sería la de negocio, pues serían sus métodos los que se invocaría de manera directa en la clase de prueba). 
-   Se definen en un paquete de igual nombre que el paquete donde se encuentra la clase bajo prueba principal.

Las clases de prueba correspondientes a pruebas de interfaz de usuario:

-   Se almacenan en el directorio `androidTest`.
-   Se denominan `<NombreEscenario>UITest.java` donde `<NombreEscenario>`es un identificador de uno de los escenarios correspondientes a las pruebas de aceptación de una historia de usuario. Por ejemplo, para una historia de usuario "Eliminar usuario", podrían definirse escenarios "EliminarUsuarioExito", "EliminarUsuarioNoExiste", etc. 
-   Se definen en un paquete de igual nombre al paquete dónde esté almacenada la vista que lanza el escenario.
