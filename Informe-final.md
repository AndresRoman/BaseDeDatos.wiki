# UNIVERSIDAD TÉCNICA PARTICULAR DE LOJA - Fundamentos de Base de Datos

**Informe Proyecto Segundo Bimestre**

**Bases de Datos NOSQL**

![](https://github.com/AndresRoman/BaseDeDatos/blob/master/Images/unnamed(1).png)
![](https://github.com/AndresRoman/BaseDeDatos/blob/master/Images/pasted%20image%20(2).png)

* Andrés Román

* Alejandro Fuertes

## Introducción

Pese a la no existencia de una definición formal, cuando hablamos de base datos NoSQL, también conocidas como «No sólo SQL», nos referimos a una amplia clase de sistemas de gestión de datos que difieren, en aspectos importantes, del modelo clásico de relaciones entre entidades existente en los sistemas de gestión bases de datos relacionales, siendo el más destacado el que no usan SQL como lenguaje principal de consulta. Aunque son conocidas desde la década de los 60 del pasado siglo, su auge actual viene determinado por el uso que, de estos sistemas han hecho las principales compañías de internet como Amazon, Google, Twitter y Facebook. Estas compañías tenían que enfrentarse a nuevos desafíos en el tratamiento de los datos motivados por el enorme crecimiento de la Web donde se requería dar respuesta a la necesidad de proporcionar información procesada a partir de grandes volúmenes de datos con unas estructuras horizontales, más o menos, similares y con aplicaciones web que debían dar respuesta a las peticiones de un número elevado e indeterminado de usuarios en el menor tiempo posible. Estas compañías se dieron cuenta de que el rendimiento y sus necesidades de tiempo real eran más importantes que la consistencia de los datos, aspecto este último al que las bases de datos relacionales tradicionales dedicaban una gran cantidad de tiempo de proceso. 

## Desarrollo

En el presente bimestre, como parte del proceso de formación se ha impuesto trabajar con una [base de datos](https://github.com/AndresRoman/BaseDeDatos/blob/master/Data_Feminicidios_Tablas.xlsx) sobre femicidios en el país de México, durante el mes de febrero. A la cual hemos rellenado con datos, reales recopilados de internet de fuentes confiables. A continuación, procedimos a normalizarla, ya que se encontraban todos los datos en una sola tabla, imposible para trabajar de forma correcta. 
Una vez normalizada, hicimos el modelo relacional, un diagrama entidad-relación, para poder trabajar correctamente en [MySQL](https://github.com/AndresRoman/BaseDeDatos/blob/master/Script_base.sql).
![](https://github.com/AndresRoman/BaseDeDatos/blob/master/Images/ModeloBD2(3).png)

_Gráfico 1. Modelo Entidad-Relación_

Así mismo, a la base normalizada la trabajamos en dos gestores de bases de datos NoSQL o no relacionales: MongoDB y Neo4j, En estos aprendimos a trabajar de otra manera a la que estamos acostumbrados con bases de datos relacionales.

### Neo4j

Una vez instalado Neo4j procedemos a insertar los datos de la base de datos normalizada. Para ello tenemos que crear nodos y sus relaciones:

1. Crear un nodo: para crear un nodo usamos la siguiente sentencia:
`CREATE (mexico:Pais { name: "Mexico" })
`

Esta sentencia nos crea el siguiente Nodo:

![](https://github.com/AndresRoman/BaseDeDatos/blob/master/Images/pasted%20image%20(4).png)

_Fig 1. Nodo padre “México”._

2. La siguiente sentencia nos explica cómo crear una relación (para crear dicha relación se deben crear previamente los dos nodos, en este caso el nodo México y el nodo Baja California):
`CREATE(dep9)-[:Pertenece_al_pais_de]->(mexico)`

Esta sentencia crea la siguiente relación:

![](https://github.com/AndresRoman/BaseDeDatos/blob/master/Images/pasted%20image%20(5).png)

_Fig 2. El departamento Baja California pertenece al país de México._

3. El siguiente script nos muestra como crear un nodo completo de un femicidio:

```
// Crear el pais
CREATE (mexico:Pais { name: "Mexico" })
// Crear la direccion
CREATE (dir1:Lugar { name: "Calle 19 Poniente y 3ra Norte" })
// Crear los departamentos
CREATE (dep1:Departamento { name: "Chiapas" })
// Crear los municipios
CREATE (mun1:Municipio { name: "Villaflores" })
// Crear las circunstancias
CREATE (cir1:Circunstancia { name: "Una mujer fue asesinada a cuchilladas y su cuerpo fue semienterrado por el feminicida, en la colonia Solidaridad, debido a rivalidad entre bandas." })
// Crear las victimas
CREATE(vic1:Victima{nombre:"Laura",apellido:"Cruz Santiago",nacionalidad:"Mexicana",edad:"22",ocupacion:""})
// Crear los agresores
CREATE(agr1:Agresor{nombre:"Roberto Carlos",apellido:"N.",nacionalidad:"Mexicana",edad:"",ocupacion:"",sentencia:"Prisión preventiva"})
// Crear los femicidios
CREATE(fem1:Femicidio{fecha:"04/02/2018",hora:"21:00",agresión_previa:"",testigos:"Vecinos"})
// Crear las causas
CREATE (cau1:Causa { name: "Puñaladas" })
CREATE (cau2:Causa { name: "Golpes" })
CREATE (cau3:Causa { name: "Asfixia" })
CREATE (cau4:Causa { name: "Disparos" })
CREATE (cau5:Causa { name: "Traumatismo Craneoencefálico" })
CREATE (cau6:Causa { name: "Descuartizamiento" })
CREATE (cau7:Causa { name: "Desconocida" })
// Crear el estado del caso
CREATE (cas1:Caso { name: "Resuelto" })
CREATE (cas2:Caso { name: "Investigación" })
// Crear la situación del agresor
CREATE (sit1:Situacion { name: "Detenido" })
CREATE (sit2:Situacion { name: "Prófugo" })
CREATE (sit3:Situacion { name: "en Prisión preventiva" })
CREATE (sit4:Situacion { name: "Desconocida" })
// Crear el tipo de arma
CREATE (arm1:Arma { name: "Arma blanca" })
CREATE (arm2:Arma { name: "Mano limpia" })
CREATE (arm3:Arma { name: "Arma de fuego" })
CREATE (arm4:Arma { name: "Cruz de madera" })
CREATE (arm5:Arma { name: "Desconocida" })
// Crear los links
CREATE(lin1:Link{url:"http://www.eluniversal.com.mx/estados/asesinan-y-semientierran-mujer-en-villaflores-chiapas",fecha:"24/01/2018",texto_completo:"Asesinan y semientierran a mujer en Villaflores, Chiapas",palabras_clave:"Feminicidio, Chiapas",autor:"Fredy Martín Pérez",categoria_url:"Estados"})
CREATE(lin2:Link{url:"https://alertachiapas.com/2018/02/07/detienen-a-sujeto-como-probable-responsable-de-feminicidio-en-villaflores/",fecha:"24/01/2019",texto_completo:"Detienen a sujeto como probable responsable de feminicio en Villaflores", palabras_clave:"",autor:"Alerta Chiapas",categoria_url:"Blog"})
CREATE(lin3:Link{url:"https://alertachiapas.com/2018/02/25/vinculan-a-proceso-a-roberto-n-como-probable-responsable-de-feminicidio-en-villaflores/",fecha:"24/01/2018",texto_completo:"Vinculan a proceso a Roberto N como probable responsable de feminicidio en Villaflores",palabras_clave:"",autor:"Alerta Chiapas",categoria_url:"Blog"})
```

4. Una vez hemos comprendido cómo ingresar un nodo y sus relaciones, procedemos a introducir el script completo para su ejecución, en el cual se ingresarán 10 femicidios diferentes.

### MongoDB 

El primer paso para realizar una base en MongoDB es instalar su software en nuestro ordenador, en nuestro caso lo obtuvimos de las fuentes oficiales de los desarrolladores. Para comenzar con nuestra base, primeramente se debe iniciar el servidor de Mongo:

![](https://github.com/AndresRoman/BaseDeDatos/blob/master/Images/unnamed(6).png)

_Fig 5. Servidor para MongoDB._

Una vez levantado el servidor se puede trabajar con Mongo y su shell, dentro de la cual se puede introducir las sentencias CRUD (Create, Read, Update, Delete).

1. La primera sentencia es _show dbs_, para mostrar las bases creadas.
2. Cómo se observa en la figura 6, el nombre de la base de datos en la que se trabajará es _proyectoDB2_.
3. Por último, ejecutamos el comando _show collections_ para obtener las colecciones existentes en esa base de datos.

![](https://github.com/AndresRoman/BaseDeDatos/blob/master/Images/pasted%20image%20(7).png)

_Fig 6. Shell de MongoDB._

MongoDB posee una interfaz gráfica llamada Compass, en la cual resulta más fácil trabajar en la inserción de datos, para este proyecto utilizaremos dicha IDE la cual también nos devuelve gráficos sobre los datos existentes en la base. Dicho programa también se puede descargar directamente de la página web de MongoDB. Lo primero a ejecutarse es la conexión al servidor, una vez realizado este paso procedemos a crear la colección, llamada Feminicidio. Dentro de dicho documento se insertan los documentos, es decir, cada uno de los feminicidios con sus atributos.

![](https://github.com/AndresRoman/BaseDeDatos/blob/master/Images/pasted%20image%20(8).png)

_Fig 7. Insert en MongoDB Compass._

Repetimos este proceso para los diez documentos de feminicidios que vamos a insertar en nuestra base de datos NoSQL. En el caso de los índices, estos serán creados automáticamente por Compass con una codificación propia.

![](https://github.com/AndresRoman/BaseDeDatos/blob/master/Images/pasted%20image%20(9).png)

_Fig 8. Tabla de documentos en MongoDB Compass._

Esta [colección de documentos ](https://github.com/AndresRoman/BaseDeDatos/blob/master/Collections.json) también podemos obtenerlas en la shell de MongoDB con la sentencia db.Feminicidio.find( ), y aparecerán todos los documentos insertados.

![](https://github.com/AndresRoman/BaseDeDatos/blob/master/Images/pasted%20image%20(10).png)

_Fig 9. Documentos en MongoDB (shell)._

Por último, se puede realizar un [análisis](https://github.com/AndresRoman/BaseDeDatos/blob/master/Schema_Analysis.json) de todos los datos insertados mediante la IDE de MongoDB Compass que nos devuelve gráficas para poder realizar estudios sobre nuestros documentos.

![](https://github.com/AndresRoman/BaseDeDatos/blob/master/Images/pasted%20image%20(11).png)

_Fig 10. Análisis del esquema en MongoDB Compass._

## Conclusiones

1. Trabajar con una base de datos relacional, se nos facilita debido a que estamos familiarizados con el entorno.
2. En una BD relacional, los datos deben cumplir requisitos de integridad tanto en tipo de dato como en compatibilidad.
3. En las bases de datos NoSQL, se pueden hacer cambios de los esquemas sin tener que parar bases de datos.
4. Las bases de datos NoSQL se pueden ejecutar en máquinas con pocos recursos.

## Anexos

[Script completo para insertar nodos y relaciones en Neo4j](https://github.com/AndresRoman/BaseDeDatos/blob/master/DB.txt)

![](https://github.com/AndresRoman/BaseDeDatos/blob/master/Images/unnamed%20(12).png)

_Fig 3. Grafo del femicidio 1._

![](https://github.com/AndresRoman/BaseDeDatos/blob/master/Images/unnamed%20(13).png)

_Fig 4. Grafo completo de los 10 femicidios._


---










