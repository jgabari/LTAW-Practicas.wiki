![](https://github.com/jgabari/LTAW-Practicas/raw/main/P0/wiki/Portada.png)

# Práctica 4: Electron Chat

## Índice
* [Documentación técnica](#documentación-técnica)
  - [Mejoras](#mejoras)
* [Manual de Usuario](#manual-de-usuario)

## Documentación técnica
Esta práctica se trata de una adaptación de la anterior a electron, es decir, convertir el servidor de la práctica 3 en una aplicación nativa.
Para ello lo primero es tener un fichero package.json que incluye los datos de la app, el script necesario para que se pueda ejecutar directamente con ```npm start``` y las dependecias que vamos a utilizar (también los datos necesarios para empaquetar el programa como mejora):
```json
{
    "name": "mi-electron-chat",
    "description": "Aplicacion de chat en Electron",
    "version": "0.1.0",
    "main": "servidor.js",
    "scripts": {
        "start": "electron .",
        "pack": "electron-builder --dir",
        "dist": "electron-builder",
        "postinstall": "electron-builder install-app-deps"
    },
    "build": {
        "appId": "mi-electron-app-1-id",
        "linux": {
            "target": [
                "portable"
            ],
            "category": "Utility"
        }
    },
    "devDependencies": {
        "electron": "^18.2.4",
        "ip": "^1.1.8",
        "qr": "^0.2.4",
        "qrcode": "^1.5.0",
        "electron-builder": "^23.0.3"
    }
}
```
Creamos un html que va a ser la página principal con lo necesario para las especificaciones de la práctica.
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <!-- Seguridad: solo ficheros locales -->
    <meta http-equiv="Content-Security-Policy" content="default-src 'self';">
    <link rel="stylesheet" href="style.css">
    <script src="render.js" defer></script>
    <title>Mi Chat en Electron</title>
</head>
<body>
    <div id="titulo">
        <h1>INTERFAZ GRÁFICA</h1>
    </div>
    <div id="datos">
        <h2>Información:</h2>
        <ul>
            <li>Version de Node: <span id="node_v" class="info"></span></li>
            <li>Version de Chrome: <span id="chrome_v" class="info"></span></li>
            <li>Version de Electron: <span id="electron_v" class="info"></span></li>
        </ul>
        <h2>Usuarios conectados:</h2>
        <span id="users_n" class="info"></span>
        <h2>URL Cliente:</h2>
        <p><span id="c_url" class="info"></span></p>
        <canvas id="canvas"></canvas>
    </div>
    <div id="mensajes">
        <p><input type="button" value="Mensaje de prueba" id="btn_test"></p>
        <h2>Mensajes:</h2>
        <p id="msgs"></p>
    </div>
</body>
</html>
```
En el servidor añadimos el código correspondiente a crear la ventana de la aplicación, darle permisos para acceder a la información del equipo y cargar el html de la página principal. También enviamos al renderizador la información referente al puerto donde vamos a escuchar. Por supuesto también se han importado los paquetes necesarios.
```javascript
electron.app.on('ready', () => {
    win = new electron.BrowserWindow({
        width: 600,
        height: 600,
        // permitir acceso al sistema
        webPreferences: {
            nodeIntegration: true,
            contextIsolation: false
        }
    })
    win.loadFile("index.html");
    win.on('ready-to-show', () => {
        win.webContents.send('port', PUERTO);
    })
});
```
Creamos el renderizador 'render.js' donde enlazamos los elementos del html y mostramos la información que se pide, parte accediendo a la info del equipo y parte recibiendola del servidor. También se envía el mensaje de test al apretar el botón y se imprimen los mensajes de los usuarios (recibidos desde el servidor).
```javascript
const electron = require('electron');
const ip = require('ip');
const qr = require('qrcode');

console.log("Hola desde el proceso de la web...");

// Elementos de la interfaz
const node_v = document.getElementById("node_v");
const chrome_v = document.getElementById("chrome_v");
const electron_v = document.getElementById("electron_v");
const users_n = document.getElementById("users_n");
const client_url = document.getElementById("c_url");
const msgs = document.getElementById("msgs");
const btn_test = document.getElementById("btn_test");
const canvas = document.getElementById("canvas");

// Acceder a la api de node para obtener la info
// Solo se puede si nos han dado permisos desde el main
node_v.textContent = process.versions.node;
chrome_v.textContent = process.versions.chrome;
electron_v.textContent = process.versions.electron;

// Informacion de los ususarios enviada por el main
electron.ipcRenderer.on('users', (event, message) => {
    users_n.textContent = message;
})

// Varible donde vamos a guardar el puerto que nos dirá el main
let puerto;

// Informacion del puerto enviada por el main
electron.ipcRenderer.on('port', (event, message) => {
    puerto = message;
    // Cadena para construir la url del cliente
    let c_url = "http://" + ip.address() + ":" + puerto + '/chat.html';
    client_url.textContent = c_url;
    qr.toCanvas(canvas, c_url);
})

btn_test.onclick = () => {
    // Enviar mensaje al proceso principal
    electron.ipcRenderer.invoke('test', "MENSAJE DE PRUEBA: Boton apretado");
}

// Mensajes que llegan por el main
electron.ipcRenderer.on('message', (event, message) => {
    msgs.innerHTML += '<p>&#62;' + message + '</p>';
})
```
El cliente no se ha modificado.
### Mejoras
* Se ha añadido el **código qr** de la url del cliente con el paquete **qrcode**, introduciéndolo al html en un canvas.
* Se ha **empaquetado** la app como ejecutable portable para Windows con el paquete **electron-builder**.


## Manual de usuario
Se accede a la app con el comando npm start o con el ejecutable portable.
Una vez en la página principal, en la parte izquierda se observa la información de:
* Versión de node
* Versión de Electron
* Versión de Chrome
* Número de usuarios conectados
* URL a la que se deben conectar los clientes para chatear
* QR correspondiente a la URL anterior
En la parte derecha está el botón de test, que sirve para mandar un mensaje de prueba a todos los usuarios, y los mensajes de los clientes.

![](https://github.com/jgabari/LTAW-Practicas/raw/main/P4/wiki/principal.jpg)