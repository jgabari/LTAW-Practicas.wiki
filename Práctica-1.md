![](https://github.com/jgabari/LTAW-Practicas/raw/main/P0/wiki/Portada.png)

# Práctica 1: Node.js

## Índice
* [Documentación técnica](#documentación-técnica)
  - [Front-End](#front-end)
  - [Back-End](#back-end)
* [Manual de Usuario](#manual-de-usuario)

## Documentación técnica
La **Práctica 1** consiste en una aplicación web que integra back-end (node.js) y front-end (html y css).
### Front-end
Para el Front-end, contamos con:
* 4 ficheros html que se irán leyendo según corresponda, partiendo de 'index.html' que es el correspondiente a la página principal.
* 1 fichero css que contiene la información relativa al estilo de toda la prática.
* 5 imágenes que se integran en los html.
### Back-end
Para el Back-end contamos con:
* 1 fichero js, que es el servidor principal 'tienda.js'.

El archivo 'tienda.js', que es básicamente un servidor http, tiene 3 bloques principales: inicialización, gestión del recurso solicitado, y lectura de ficheros.
#### Bloque 1: Inicialización.
En este bloque, se importan los módulos que vamos a utilizar (http y fs), se construye la URL que ha solicitado el cliente y se inicializan algunas de las constantes y las variables que se van a utilizar en todo el programa, incluyendo el propio servidor.
```javascript
const http = require('http');
const fs = require('fs');

const PUERTO = 9090;

const pagina_error = `
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mi tienda</title>
</head>
<body>
    <h1>ERROR</h1>
    <h3>Recurso no encontrado o no compatible<h3>
</body>
</html>
`

const server = http.createServer((req, res) => {

    console.log("_____________________________________________");
    console.log("Petición recibida!");

    //Valores por defecto de la respuesta
    let code = 200;
    let code_msg = 'OK';
    let page = '';
    
    //Construyo la URL que ha solicitado el cliente y extraigo el recurso solicitado
    const url = new URL(req.url, 'http://' + req.headers['host']);
    console.log('RECURSO PEDIDO: ' + url.pathname);
```
#### Bloque 2: Gestión del recurso solicitado.
En este bloque dependiendo del recurso solicitado en la URL se decide las acciones a llevar a cabo y el fichero que se va a leer y/o enviar en el siguiente bloque.
```javascript
    //Saco el nombre del fichero que tengo que buscar
    let fichero = '';
    if (url.pathname=='/') {
        fichero = 'index.html';
    } else if (url.pathname=='/favicon.ico') {
        fichero = 'icono.png';
    } else {
        fichero = url.pathname.slice(1);
    }
    console.log("FICHERO QUE SE BUSCA: " + fichero);
```
#### Bloque 3: Lectura de ficheros.
En este último bloque lo principal es que se construye la respuesta del servidor a la solicitud del cliente. Esto se hace leyendo el fichero que se había decidido en el bloque anterior y dependiendo del tipo del fichero y del contenido, se construye la respuesta del servidor y se envía.
```javascript
    //Lectura asincrona del fichero
    fs.readFile(fichero, (err, data) => {

        if (err) {
            //Si no se encuentra el fichero
            console.log("Error!");
            console.log(err.message);
            code = 404;
            code_msg = "Not Found";
            res.setHeader('Content-Type', 'text/html');
            page = pagina_error;
        } else {
            console.log("Fichero encontrado!");
            //Extraigo la extension del nombre del fichero segun cual sea
            //hago la respuesta que corresponda
            punto = fichero.indexOf('.');
            extension = fichero.slice(punto + 1);
            if (extension == 'html'){
                res.setHeader('Content-Type', 'text/html');
            } else if (extension == 'jpg'){
                res.setHeader('Content-Type', 'image/jpg');
            } else if (extension == 'png') {
                res.setHeader('Content-Type', 'image/png');
            } else if (extension == 'css') {
                res.setHeader('Content-Type', 'text/css');
            }
            page = data;
        }
        //Asigno los valores de la respuesta y la envio
        res.statusCode = code;
        res.statusMessage = code_msg;
        res.write(page);
        res.end();
        console.log("Respuesta enviada!");
    })
});
```

El archivo termina lanzando el servidor que hemos creado:
```javascript
//Lanzo el servidor
server.listen(9090);
console.log('Servidor escuchando en el puerto ' + PUERTO);
```

## Manual de usuario
Esta práctica simula una tienda online de productos, en este caso de los discos del artista 'Bad Bunny'.

![](https://github.com/jgabari/LTAW-Practicas/raw/main/P1/wiki/pagina_principal.jpg)

La página principal contiene las carátulas y los nombres de los tres discos que se "venden" en la parte central.
Al clicar en cualquiera de los nombres o de las imágenes de los productos te lleva a la página de dicho producto, donde hay algo de información y un enlace para volver a la página principal.

![](https://github.com/jgabari/LTAW-Practicas/raw/main/P1/wiki/pagina_producto.jpg)
