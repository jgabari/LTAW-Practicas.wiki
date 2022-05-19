![](https://github.com/jgabari/LTAW-Practicas/raw/main/P0/wiki/Portada.png)

# Práctica 2: Interacción cliente-servidor

## Índice
* [Documentación técnica](#documentación-técnica)
  - [Front-End](#front-end)
  - [Back-End](#back-end)
* [Manual de Usuario](#manual-de-usuario)

## Documentación técnica
La **Práctica 2** consiste en una ampliación de la anterior, esta vez con páginas dinámicas, bases de datos y otras mejoras respecto a la Práctica 1.
### Front-end
Para el Front-end, contamos con:
* 10 ficheros html que se irán leyendo según corresponda, partiendo de 'index.html' que es el correspondiente a la página principal.
* 1 fichero css que contiene la información relativa al estilo de toda la prática.
* 6 imágenes que se integran en los html.
### Back-end
Para el Back-end contamos con:
* 2 ficheros js, de los cuales uno es el servidor principal 'tienda.js' y el otro el cliente que funciona en segundo plano para la búsqueda 'cliente.js'.

El archivo 'tienda.js', que es básicamente un servidor http, tiene 3 bloques principales: inicialización, gestión del recurso solicitado, y lectura de ficheros.
#### Bloque 1: Inicialización.
En este bloque, se importan los módulos que vamos a utilizar (http y fs), se lee la base de datos, se construye la URL que ha solicitado el cliente y se inicializan algunas de las constantes y las variables que se van a utilizar en todo el programa, incluyendo el propio servidor.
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

const FICHERO_JSON = 'tienda.json';
let tienda_json = fs.readFileSync(FICHERO_JSON);
let tienda = JSON.parse(tienda_json);
let lista_productos = [];
tienda.productos.forEach((element) => {
    lista_productos.push(element.nombre);
})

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

    //Inicialización de variables
    let fichero = '';
    let nickname = '';
    let direccion = '';
    let tarjeta = '';
    let nuevo_pedido = {};
    let cookie = '';
    let cookie_carrito = 'carrito=';
    let carrito = [];
```
#### Bloque 2: Gestión del recurso solicitado.
En este bloque se extraen las cookies si las hubiese y dependiendo del recurso solicitado en la URL se decide las acciones a llevar a cabo y el fichero que se va a leer y/o enviar en el siguiente bloque.
```javascript
    //Extraigo las cookies si las hay
    cookie = req.headers.cookie;
    if (cookie) {
        let pares = cookie.split(';');
        pares.forEach((element, index) => {
            let [nombre, valor] = element.split('=');
            if (nombre.trim() === 'user') {
                nickname = valor;
            } else if (nombre.trim() === 'carrito') {
                cookie_carrito = element;
                carrito = valor.split(':');
                carrito.pop();
            }
        });
    }

    // Saco el nombre del fichero que tengo que buscar
    if (url.pathname=='/') {
        fichero = 'index.html';
    } else if (url.pathname=='/favicon.ico') {
        fichero = 'icono.png';
    } else if (url.pathname=='/productos') {
        fichero = 'tienda.json';
    } else if (url.pathname == '/login') {
        nickname = url.searchParams.get('nick');
        console.log("Login: " + nickname);
        found = false;
        for (i = 0; i < tienda.usuarios.length; i++) {
            if (tienda.usuarios[i].nickname == nickname) {
                found = true;
            }
        }
        if (found == true) {
            res.setHeader('Set-Cookie', "user="+nickname);
            fichero = 'bienvenida.html';
        } else {
            fichero = 'login_error.html';
        }
    } else if (url.pathname == '/finalizar') {
        fichero = 'compra_realizada.html';
        direccion = url.searchParams.get('direccion');
        tarjeta = url.searchParams.get('tarjeta');
        nuevo_pedido = {"nickname": nickname,"direccion":direccion,"tarjeta":tarjeta,"producto":carrito};
        tienda['pedidos'].push(nuevo_pedido);
        tienda_json = JSON.stringify(tienda);
        fs.writeFileSync(FICHERO_JSON, tienda_json);
    } else if (url.pathname == '/login.html') {
        fichero = 'login.html';
        if (nickname) {
            fichero = 'yalogeado.html';
        }
    } else if (url.pathname == '/carrito_x100pre') {
        if (nickname) {
            cookie_carrito += "x100pre:"
            res.setHeader('Set-Cookie', cookie_carrito);
        }
        fichero = 'producto1.html';
    } else if (url.pathname == '/carrito_yhlqmdlg') {
        if (nickname) {
            cookie_carrito += "yhlqmdlg:"
            res.setHeader('Set-Cookie', cookie_carrito);
        }
        fichero = 'producto2.html';
    } else if (url.pathname == '/carrito_ultimotour') {
        if (nickname) {
            cookie_carrito += "elultimotourdelmundo:";
            res.setHeader('Set-Cookie', cookie_carrito);
        }
        fichero = 'producto3.html';
    } else if (url.pathname == '/busqueda') {
        fichero = 'index.html';
    } else if (url.pathname == '/buscar') {
        let se_busca = url.searchParams.get('producto');
        se_busca = se_busca.toUpperCase();
        if (se_busca == 'X100PRE') {
            fichero = 'producto1.html';
        } else if (se_busca == 'YHLQMDLG') {
            fichero = 'producto2.html';
        } else if (se_busca == 'ELULTIMOTOURDELMUNDO') {
            fichero = 'producto3.html';
        } else {
            fichero = 'index.html';
        }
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
            } else if (extension == 'json') {
                res.setHeader('Content-Type', 'application/json');
            } else if (extension == 'js') {
                res.setHeader('Content-Type', 'aplication/javascript');
            }
            page = data;
            if (fichero == 'bienvenida.html' || fichero == 'login_error.html' || fichero == 'yalogeado.html') {
                page = page.toString().replace("USUARIO", nickname);
            } else if (fichero == 'index.html') {
                if (url.pathname == '/busqueda') {
                    res.setHeader('Content-Type', "application/json");
                    //-- Leer los parámetros
                    let param1 = url.searchParams.get('param1');
                    param1 = param1.toUpperCase();
                    let result = [];
                    for (let prod of lista_productos) {
                        //-- Pasar a mayúsculas
                        prodU = prod.toUpperCase();
                        //-- Si el producto comienza por lo indicado en el parametro
                        //-- meter este producto en el array de resultados
                        if (prodU.startsWith(param1)) {
                            result.push(prod);
                        }
                    }
                    page = JSON.stringify(result);
                } else if (nickname) {
                    const ENLACE_LOGIN = '<a href="login.html">-LOGIN</a>';
                    const NOMBRE_USUARIO = nickname;
                    page = page.toString().replace(ENLACE_LOGIN, NOMBRE_USUARIO);
                }
            } else if (fichero == 'finalizar_compra.html') {
                let LISTACARRITO = '<ul>';
                carrito.forEach((element) => {
                    LISTACARRITO += '<li>'+element+'</li>';
                })
                LISTACARRITO += '</ul>';
                page = page.toString().replace('LISTACARRITO', LISTACARRITO);
            } else if (fichero == 'producto1.html') {
                const DESCRIPCION = tienda.productos[0].descripcion;
                page = page.toString().replace('DESCRIPCIONJSON', DESCRIPCION);
            } else if (fichero == 'producto2.html') {
                const DESCRIPCION = tienda.productos[1].descripcion;
                page = page.toString().replace('DESCRIPCIONJSON', DESCRIPCION);
            } else if (fichero == 'producto3.html') {
                const DESCRIPCION = tienda.productos[2].descripcion;
                page = page.toString().replace('DESCRIPCIONJSON', DESCRIPCION);
            }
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

El cliente que trabaja en segundo plano se divide en 3 bloques importantes: elementos del html, gestión de la respuesta del servidor y construcción de la petición.
#### Bloque 1: Elementos html.
En este primer bloque se guardan como variables los elementos del html que vamos a modificar.
```javascript
console.log("Ejecutando Javascript...");

//-- Elementos HTML para mostrar informacion
const display1 = document.getElementById("display1");

//-- Caja de busqueda
const caja = document.getElementById("caja");
```
#### Bloque 2: Gestión de la respuesta del servidor.
Aquí se procesa la respuesta del servidor con la información relativa al autocompletado de la búsqueda de productos en la tienda y se presenta al cliente mediante el html.
```javascript
//-- Retrollamda del boton de Ver productos
caja.oninput = () => {

    //-- Crear objeto para hacer peticiones AJAX
    const m = new XMLHttpRequest();

    //-- Función de callback que se invoca cuando
    //-- hay cambios de estado en la petición
    m.onreadystatechange = () => {

        //-- Petición enviada y recibida. Todo OK!
        if (m.readyState==4) {

            //-- Solo la procesamos si la respuesta es correcta
            if (m.status==200) {

                //-- La respuesta es un objeto JSON
                let productos = JSON.parse(m.responseText)

                console.log(productos);

                //-- Borrar el resultado anterior
                display1.innerHTML = "";

                //--Recorrer los productos del objeto JSON
                for (let i=0; i < productos.length; i++) {

                    //-- Añadir cada producto al párrafo de visualización
                    display1.innerHTML += productos[i];

                    //-- Separamos los productos por lineas
                    if (i < productos.length-1) {
                    display1.innerHTML += '<br>';
                    }
                }

            } else {
                //-- Hay un error en la petición
                //-- Lo notificamos en la consola y en la propia web
                console.log("Error en la petición: " + m.status + " " + m.statusText);
                display2.innerHTML += '<p>ERROR</p>'
            }
        }
    }

    console.log(caja.value.length);
```
#### Bloque 3: Petición al servidor.
En este bloque se realiza la petición al servidor en función de lo que escriba el cliente en la barra de búsqueda.
```javascript
    //-- La peticion se realiza solo si hay al menos 3 caracteres
    if (caja.value.length >= 3) {

      //-- Configurar la petición
      m.open("GET","/busqueda?param1=" + caja.value, true);

      //-- Enviar la petición!
      m.send();
      
    } else {
        display1.innerHTML="";
    }
}
```

## Manual de usuario
Esta práctica simula una tienda online de productos, en este caso de los discos del artista 'Bad Bunny'.

![](https://github.com/jgabari/LTAW-Practicas/raw/main/P2/wiki/pagina_principal.jpg)

La página principal contiene las carátulas y los nombres de los tres discos que se "venden" en la parte central y las opciones para loguearse, finalizar la compra o buscar un producto en la parte superior.
Al clicar en cualquiera de los nombres o de las imágenes de los productos te lleva a la página de dicho producto, donde hay algo de información y opciones para añadirlo al carrito (todas las veces que se quiera) o volver a la página principal.

![](https://github.com/jgabari/LTAW-Practicas/raw/main/P2/wiki/pagina_producto.jpg)

Si clicas en la opción de LOGIN te lleva a una página con un formulario para introducir el nombre de usuario.

![](https://github.com/jgabari/LTAW-Practicas/raw/main/P2/wiki/login.jpg)

Si el usuario introducido ya estaba registrado en la base de datos, te da la bienvenida.

![](https://github.com/jgabari/LTAW-Practicas/raw/main/P2/wiki/bienvenida.jpg)

Tras loguearse y volver a la página principal, donde antes aparecía el botón de login ahora aparece el nombre de usuario con el que se ha iniciado sesión y si se le clica aparece un aviso de que ya está logueado.

![](https://github.com/jgabari/LTAW-Practicas/raw/main/P2/wiki/yalogueado.jpg)

Volviendo a la página de inicio, si se clica en FINALIZAR COMPRA, aparece otra página con una lista de los productos que hay en el carrito y un formulario para introducir la dirección de envío y el número de tarjeta.

![](https://github.com/jgabari/LTAW-Practicas/raw/main/P2/wiki/finalizar_compra.jpg)

Al clicar en Enviar, aparece otra página que le avisa de que la compra ha sido realizada.

![](https://github.com/jgabari/LTAW-Practicas/raw/main/P2/wiki/compra_realizada.jpg)

También en la página principal, se puede buscar un producto escribiéndolo en la barra de búsqueda de la parte superior. Al escribir 3 caracteres que coincidan con los 3 primeros caracteres del nombre de algún producto, la página te mostrará dichos productos debajo de la barra de búsqueda.

![](https://github.com/jgabari/LTAW-Practicas/raw/main/P2/wiki/busqueda.jpg)



