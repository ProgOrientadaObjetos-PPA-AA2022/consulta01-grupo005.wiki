# **1.	CLASES EN PYTHON:**

Es un tipo de dato establecido por el usuario, a la vez de crear las clases hay una estrecha relación con el establecimiento de objetos de ese mismo tipo de dato. Metiéndonos más en el tema de clases en el lenguaje de programación Python es considerado el primordial para programación orientado a objetos.

>Es un tipo de dato establecido por el usuario, a la vez de crear las clases hay una estrecha relación con el establecimiento de objetos de ese mismo tipo de dato. Metiéndonos más en el tema de clases en el lenguaje de programación Python es considerado el primordial para programación orientado a objetos.

Hay que recalcar que se encuentra en uno de los más básicos para la creación de clases, se utiliza para crear una plantilla donde dentro de esta clase se creerán los objetos, definen sus características y a su vez es donde se encontrará la información que tendrá el objeto que se ha creado.

En una clase contiene datos y funcionalidades, cuando se define una clase se ingresa a su vez tipos de datos como: int, float,str (String), list (listas),tuple (colección de datos); que nos permite crear estructuras de datos más complejas a su vez de tal manera que sea más ordenado a la hora de hacer varios procesos en un mismo programa.

Si se desea instanciar una clase no se hace el uso de “new” como normalmente se haría en otro lenguaje de Programación, sino que llamamos a la clase como si fuera un método, pasando argumentos que se definen en este lenguaje de la siguiente manera: __init__ Hay que recalcar que se encuentra en uno de los más básicos para la creación de clases, se utiliza para crear una plantilla donde dentro de esta clase se creerán los objetos, definen sus características y a su vez es donde se encontrará la información que tendrá el objeto que se ha creado.

En una clase contiene datos y funcionalidades, cuando se define una clase se ingresa a su vez tipos de datos como: int, float,str (String), list (listas),tuple (colección de datos); que nos permite crear estructuras de datos más complejas a su vez de tal manera que sea más ordenado a la hora de hacer varios procesos en un mismo programa.

Si se desea instanciar una clase no se hace el uso de “new” como normalmente se haría en otro lenguaje de Programación, sino que llamamos a la clase como si fuera un método, pasando argumentos que se definen en este lenguaje de la siguiente manera: __init__

**1.1.	¿Cómo crear una clase en Python?**

     Con la información anteriormente mencionado sobre el concepto de una clase se entiende la mayor parte de cómo crear una clase, pero a continuación se mostrará una pequeña explicación de su creación:

*) Para generar una clase se hace uso de la palabra “class” que es distinguida en este lenguaje de programación.
*) Seguido de la palabra “class” se ingresa el nombre de la clase que el usuario desea, tomando en cuenta que la primera letra del nombre que desea escribir va en mayúscula y lo demás en minúscula 
*) A continuación se llena la clase ya sea con métodos que deberán contener al menos un argumento y lo que deseemos programar en ese momento.
 
![image](https://user-images.githubusercontent.com/92802841/171765493-7ee3b262-5dd3-47ed-955d-10946a8ac801.png)


**1.2.	Métodos de clase**
     Son aquellos que están relacionados de manera directa con los atributos definidos por el usuario, en el lenguaje de programación Python nos permite en ciertos casos el uso de métodos que trabajen con elementos de una clase del cual el objeto es escrito.
     Para comenzar a definir un método de clase se hace el uso del @classmethod y por entendimiento se utiliza el prefijo “cls” para referirse a los atributos de clase como un argumento inicial en lugar de “self”

 
![image](https://user-images.githubusercontent.com/92802841/171765858-bf6cb50b-dc11-4fb6-a684-69eb27fbe0f5.png)


**1.3.	Métodos estáticos**
     Son aquellos que hacen referencia a los métodos e instancias de una clase, hacen el uso del decorador @staticmethod y la diferencia de este método es que no hace uso de ningún argumento inicial, la explicación de que no utilizan el argumento inicial es que los métodos no pueden interactuar con los atributos y métodos de la instancia. Estos métodos hacen referencia a que un método no modificará el estado de la instancia ni la clase

 
![image](https://user-images.githubusercontent.com/92802841/171765909-b96d5994-0e79-44ed-9f05-72fb6eb2ffbc.png)


**1.4.	Métodos de Instancia**
     Estos métodos son los más usados y normales en el estudio de métodos en Python, reciben de entrada de parámetro “self” como a más argumentos, que nos indica a la instancia que llama al método. Pueden acceder y por lo tanto modificar los atributos del objeto dado, se pueden acceder a otros métodos y dado que desde el objeto “self” se puede acceder a la clase con `self.class` que pueden modificar el estado de la clase.
 
![image](https://user-images.githubusercontent.com/92802841/171766064-c386726d-3fd1-4e69-90e4-27ba823efaed.png)

# **2.	Constructores en Python y su principal objetivo.**

     Al constructor se tiene la abreviatura de “ctor” llamada así para crear a un objeto a partir de la clase creada anteriormente explicada y permite que esta clase se inicialice los atributos dados por el usuario, pero solo los objetos inmutables deben inicializarse con el constructor.

    La palabra clave para crear un constructor dentro de la clase se denomina como “__init__()”.Se usa principalmente para crear instancias de un objeto, su principal objetivo es asignar valores ya sean tipo string, int, double, etc (en idioma de Python), a los componentes de datos de una clase cuando se genera un objeto dentro de esta. Como primer argumento recibe la palabra “self” que nos permite acceder a los métodos de la clase.

     Dentro del lenguaje de programación existe un manera para tener varios constructores en la misma clase con la palabra de __init__ , el ultimo sobrescribe todos los constructores anteriores.
     La palabra antes mencionada que sirve para crear el constructor en la matera de Programación Orientada a Objetos, dentro de la clase es un método reservado en el lenguaje de programación Python.

**2.1.	Ventajas de usar __init__**

-	Primer método que se ejecuta cuando se crea el objeto por el programador.
-	Es de manera automática.
-	Se ejecuta de forma inmediata al momento de que se crea el objeto por parte del programador.
-	Es un método muy usado, pero a su vez es opcional.

**2.2.	Tipos de Constructores**
_*) Constructor Predeterminado_
Es uno de los constructores más simples utilizados por estudiantes, este constructor no acepta ningún argumento; el único argumento que hace referencia es a la instancia que se está construyendo, es decir está de forma automática.

_*) Constructor Parametrizado_
Tiene un cierto rasgo de igualdad, en el que el constructor toma su primer argumento como una referencia a la instancia que se está construyendo “self”, solo con la diferencia de que lo demás es dado e ingresado por el programador. 

**2.3.	¿Qué es la palabra self en los constructores?**
Esta palabra utiliza los programadores para poder acceder a los métodos y atributos que se encuentras dentro de la clase ya creada y por lo tanto vincula los atributos con los argumentos.

![image](https://user-images.githubusercontent.com/92802841/171766179-d2105290-a8bf-4006-a4c4-9d7f7867ed65.png)

**2.4.	¿Qué es el comando “show”?**
Este comando nos sirve para poder ver los gráficos tanto en la línea de código presentado, con un scrip o el interpretador automático de Python; en palabras más sencillas este comando sirve para mostrar todo lo que el programador desee que salga según su línea de código en Python

# **3.	Objetos en Python**
     Los objetos son datos agrupados en unidades, la relación entre los datos y las operaciones que pueden realizarse (obtienen sus variables y funciones de las clases); sirven para crear tu propio tipo de dato, es considerado uno de los principales bloques en el desarrollo dentro de este lenguaje de código.
     Nos permite separar los distintos elementos de un programa, hacen uso tanto de los procedimientos y las variables al objeto. Antes de definir los objetos de una clase es importante definir sus atributos, para esto existen dos tipos de atributos llamados:
_*) Atributos de instancia. -_
Pertenecen a la clase creada o al objeto, además tienen atributos exclusivos de cada instancia.
_*) Atributos de clase. –_
Como su nombre lo dice son atributos que se ubican y pertenecen en la clase, y como resultado es más común para los objetos creados.

![image](https://user-images.githubusercontent.com/92802841/171766318-589a55a1-80ee-43c7-886d-6cf95a0c27f4.png)

**3.1.	Comandos:**
dir (objeto) = Devuelve una lista con nombres tanto de atributos y métodos de objeto.
Para acceder a atributos y métodos de un objeto se pone el nombre del objeto y a continuación el operador punto y el nombre del atributo deseado.
*) objeto.atributo: accede al atributo del objeto.
 *) objeto.metodo(parámetros) : Ejecuta el método del objeto con los parámetros que se ingresen.

















**# Bibliografía:**
-	Ragman,A.(s.f).Cómo funcionan las clases y objetos en Python.Programacin.net.https://programacion.net/articulo/como_funcionan_las_clases_y_objetos_en_python_1505
-	Docs,MK.(2013-2022).Clases. Tutoría de Python.https://tutorial.recursospython.com/clases/
-	Recursos.P.(2013-2022).Clases y orientación a objetos.Recursos Python.https://recursospython.com/guias-y-manuales/clases-y-orientacion-a-objetos/
-	Libro.P.(2022).Crear clase Python. El libro de Python.https://ellibrodepython.com/crear-clase-python
-	Mariano .(abril,2019). Clases en Python(Programación orientada a objetos).Tutoriales de Python básico .https://pythones.net/clases-y-metodos-python-oop/#¿Que_es_una_clase_en_Python
-	Covantec.(2014-2019).Programación orientada a objetos. Entrenamiento Python.https://entrenamiento-python-basico.readthedocs.io/es/latest/leccion9/poo.html
-	Lozano.J.(2018-2022).Programacion orientada a objetos(POO)en Python.J2LOGO.https://j2logo.com/python/tutorial/programacion-orientada-a-objetos/#poo-clases-objetos
-	Parzibyte.(junio 30,2019).Clases y constructores en Python:programación orientada a objetos.Parzibyte`sblog.https://parzibyte.me/blog/2019/06/30/clases-constructores-python-poo/#Definicion_de_una_clase_en_Python
-	Vivekkotharu.(2022 act).Constructores en Python.Acervo Lima.https://es.acervolima.com/constructores-en-python/
-	https://www.linuxteaching.com/article/python_class_constructor#what_is_a_class_constructor_in_python
-	Shubhamsingh10.(2022 act).Matplotlib.pyplot.show().Acervo Lima.https://es.acervolima.com/matplotlib-pyplot-show-en-python/
-	Bahit,Eugenia.(2011-2013).Programacion Orientada a Objetos.uniwebsidad.https://uniwebsidad.com/libros/python/capitulo-5/programacion-orientada-a-objetoshttps://aprendeconalf.es/docencia/python/manual/objetos/

