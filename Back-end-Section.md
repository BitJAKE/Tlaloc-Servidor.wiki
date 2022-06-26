1. [Encargadas de Backend](#encargadas-de-back-end)
2. [Tecnologías utilizadas para el Back-end](#tecnologías-utilizadas-para-el-back-end)
3. [Misceláneo](#misceláneo)

# Encargadas de Back-end

Esta área estuvo a cargo de [Andrea Morales](https://github.com/Rafterminador) y [Zoila Sánchez](https://github.com/ZoilaSanchez). La construcción fue realizada de modo que el backend fuera una API, para que así el proyecto tenga una arquitectura desacoplada lo que nos permitirá tener una escalabilidad mejor de cara al futuro para añadir nuevas funcionalidades de una manera más eficiente y, con el fin de cumplir este objetivo, además se implementó una Base de Datos NoSQL y un servicio de almacenamiento en la nube para tener un acceso mejor a los datos e imágenes que se manipularan en Tláloc.

# Tecnologías utilizadas para el Back-end

Para la construcción del lado de Back-end se usaron las tecnologías de Node.js, Express para exponer los métodos y endpoints HTTP de la API. Para la parte de la base de datos se utilizó Mongo DB y para el almacenamiento en la nube de imágenes se implementó Cloudinary. Tambien se utilizo Postman para el testeo de los endpoints que se crearon para la API. Por último, para el deploy de la API se utilizó Heroku, ya que fue la opción más factible que encontramos.

# Colecciones de la base de datos

### Colección para un blog

```JSON
{
  "_id": "62b8bdddf45048e34b1488ca",
  "nombre": "¿Do sunt est anim ut?",
  "descripcion": "Do sunt est anim ut nulla culpa tempor nostrud nostrud est Lorem sunt enim.",
  "usuario": "Ea ipsum",
  "contenido": [],
  "imagenes": [],
  "tipo": "blog",
  "createdAt": "2022-06-26T02:01:01.484Z",
  "updatedAt": "2022-06-26T02:01:01.484Z"
}
```

### Colección para un evento

```JSON
  {
    "_id": "62b8bdddf45048e34b1488ca",
    "nombre": "Do sunt est anim ut",
    "telefono": "99999999",
    "direccion": "nulla culpa",
    "descripcion": "Do sunt est anim ut nulla culpa tempor nostrud nostrud est Lorem sunt enim.",
    "fecha_hora": "2018-03-29T12:00:00.000Z",
    "estado": "En curso",
    "lugar": "Ea ipsum",
    "contenido": [],
    "imagenes": ["62b8bdddf45048e34b1488ca"],
    "tipo": "evento",
    "createdAt": "2022-06-26T03:07:00.325Z",
    "updatedAt": "2022-06-26T03:12:36.555Z"
  }
```

### Colección para una imagen

```JSON
{
  "_id": "62b8bdddf45048e34b1488ca",
  "public_id": "tlaloc/sdjsajkdjsadj",
  "secure_url": "https://res.cloudinary.com/dzdoi1gfv/culpa/culpa/v5456456/tlaloc/nostrud.jpg",
  "contenido": "62b5f9db59824d3bc680c2ec",
  "createdAt": "2022-06-24T17:52:44.725Z",
  "updatedAt": "2022-06-24T17:52:44.725Z"
}
```

# Misceláneo

Por último, en este apartado se encontrarán los enlaces a las documentaciones correspondientes de las tecnologías utilizadas para desarrollar el Back-end de Tláloc

[Node.js Docs](https://nodejs.org/es/docs/)

[Express Docs](https://expressjs.com/es/)

[MongoDB Docs](https://www.mongodb.com/docs/)

[Cloudinary Docs](https://cloudinary.com/documentation)

[Postman Docs](https://learning.postman.com/docs/getting-started/introduction/)

[Heroku Docs](https://devcenter.heroku.com/categories/reference)
