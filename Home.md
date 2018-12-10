# API REST con NODE, EXPRESS, MONGODB y MONGOOSE

## Node
Concebido como un entorno de ejecución de JavaScript orientado a eventos asíncronos, Node está diseñado para construir aplicaciones en red escalables.

Con este sencillo código tenemos un servidor escuchando por el puerto 3000 por defecto.

<pre><code>
const express = require('express');

//crea la app
const app = express();

//Configurando el puerto del servidor
const port = process.env.PORT || 3000;

app.listen(port, () => {
    console.log(`Servidor escuchando por el puerto ${port} ....`);
});
</code></pre>

Sobre este servidor y con el módulo express podemos comenzar a construir la aplicación de red.

https://nodejs.org/es/about/

## Express

Express es una infraestructura de aplicaciones web Node.js mínima y flexible que proporciona un conjunto sólido de características para las aplicaciones web y móviles.

API
Con miles de métodos de programa de utilidad HTTP y middleware a su disposición, la creación de una API sólida es rápida y sencilla.

En este proyecto se usa un Middleware para el manejo de los enrutamientos.

` app.use('/api', require('./routes/api')); `

https://expressjs.com/es/

### Router-level middleware
Usamos los métodos GET, POST ,PUT y DELETE del router.

Un ejemplo del GET. Cuando ponemos en la ruta _api/restaurante_ el servidor nos reponde con los retaurantes(En nuestro proyecto solo trabajamos con uno).

<pre><code>
router.get('/restaurante', (req, res, next) => { 
    Restaurante.find({}).then((restaurante) => {
        res.status(200).send({ restaurante: restaurante });
    }).catch(next);
});
</code ></pre>

**Nota:** Para omitir el resto de las funciones de middleware del enrutador, llamar a next ('enrutador') para pasar el control nuevamente fuera de la instancia del enrutador.

## MongoDb
Es un base de datos que almacena datos como documentos. Lo más común es que estos documentos se parezcan a una estructura similar a JSON.

Los documentos irán dentro de una colección. Sería lo equivalente a tablas y registros en una base de datos relacional.

Entre algunas de las ventajas de usar MongoDB está la flexibilidad en la estructura, dentro de una colleción pued haber documentos con diferentes estructuras de datos. En la relacionales las tablas tienen un número fijo de campos que complica su modificación.

## Mongoose
Es un Object Document Mapper(ODM). Esto significa que se pueden definir objetos con un esquema fuertemente tipado que se asigna a un documento MongoDB.

https://code.tutsplus.com/es/articles/an-introduction-to-mongoose-for-mongodb-and-nodejs--cms-29527

ShemaTypes:

*     String (Cadena)
*     Number (Número)
*     Date (Fecha)
*     Buffer
*     Boolean (Booleano)
*     Mixed (Mixto)
*     ObjectId
*     Array (Matriz)

Cada tipo de datos le permite especificar:

*  Un valor predeterminado
*  Una funcción de valdación personalizada
*  Indica que se requiere un campo

*     Un valor predeterminado
*     Una función de validación personalizada
*     Indica que se requiere un campo
*     Una función get que le permite manipular los datos antes de que se devuelva como un objeto
*     Una función de conjunto que le permite manipular los datos antes de guardarlos en la base de datos
*     Crear índices para permitir que los datos se obtengan más rápido


## Schemas
Todo en Mongoose comienza con un Schema. Cada Schema mapea una colección MongoDB y define el formato del documento para una colección.

Para usar la definición del Schema necesitamos convertirlo en un Modelo, que será con lo que trabajemos ya que una instancia de un modelo es un documento.

## Documents
Son instancias de su modelo 

## Sub Docs
Son documentos embebidos dentro de otros documentos. Esto significa que podemos anidar Schemas dentro deotors Schemas. Mongoose tiene dos conceptos de subdocumentos: Arrays de subdocumentos y un único subdocumento anidado.
El subdocumento es similar a un documento normal, pero su mayor diferencia es que el **subdocumento no puede ser guardado de forma individual, es guardado cuando el documento padre es guardado**. En otras palabras el subdocumento no tiene vida al margen del documento padre.



