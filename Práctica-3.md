![](https://github.com/jgabari/LTAW-Practicas/raw/main/P0/wiki/Portada.png)

# Práctica 3: WebSockets Chat

## Índice
* [Documentación técnica](#documentación-técnica)
  - [Servidor](#servidor)
  - [Cliente](#cliente)
* [Manual de Usuario](#manual-de-usuario)

## Documentación técnica
En ésta práctica se está programando una aplicación web de chat utilizando websockets a través de Sockets.io.
Esta aplicación consta de:
* Un fichero html que contiene principalmente un input de texto identificado como 'msg_entry' y un párrafo identificado como 'display'.
* Un fichero css para dar estilo a la aplicación.
* Dos ficheros js, servidor y cliente.
### Servidor
El servidor se puede dividir en 2 bloques:
#### Bloque 1: Inicialización
Este primer bloque es en el que se importan los módulos que vamos a necesitar y se inicializan algunas variables o constantes. También se crea la aplicación web, el servidor http asociado a la aplicación y el servidor de websockets asociado al servidor http. Al final del bloque se le indica al servidor que le tiene que enviar al cliente la biblioteca socket.io.
```javascript
const socket = require('socket.io');
const http = require('http');
const express = require('express');
const colors = require('colors');

const PUERTO = 8080;

const LISTA_COMANDOS = `
<ul style="color:red">
<li>&#47;help -&#62; lista de comandos.</li>
<li>&#47;list -&#62; numero de usuarios conectados.</li>
<li>&#47;hello -&#62; saludo del servidor.</li>
<li>&#47;date -&#62; fecha.</li>
</ul>
`;

let contador = 0;

const app = express();

const server = http.Server(app);

const io = socket(server);

app.use('/', express.static(__dirname + '/'));
```
#### Bloque 2: Gestión del Socket
En el segundo bloque es donde se gestionan todos los eventos que pueden ocurrir en nuestra aplicación, dentro del evento de la conexión. Al iniciar la conexión se avisa a todos los usuarios de que hay un nuevo participante y al nuevo se le da la bienvenida. A partir de ahí se da cobertura a los eventos: desconexión de un cliente, recepción de un mensaje y ejecución de comandos por parte de un usuario.
```javascript
io.on('connect', (socket) => {
    console.log('**NUEVA CONEXION**'.yellow);
    contador += 1;
    io.emit('server_msg', 'Nuevo participante');
    socket.emit('server_msg', 'Bienvenido/a al MINI-CHAT!');
    socket.on('disconnect', function(){
        console.log('**CONEXION TERMINADA**'.yellow);
    })
    socket.on('message', (msg) => {
        console.log('Mensaje recibido: ' + msg.blue);
        io.send(msg);
    })
    socket.on('help', () => {
        socket.emit('server_msg', LISTA_COMANDOS);
    })
    socket.on('list', () => {
        socket.emit('server_msg', contador + ' usuarios conectados.');
    })
    socket.on('hello', () => {
        socket.emit('server_msg', 'Hola! Que tal?');
    })
    socket.on('date', () => {
        socket.emit('server_msg', Date());
    })
})
```
El fichero termina iniciando el servidor http.
```javascript
server.listen(PUERTO);
console.log('Escuchando en puerto: ' + PUERTO);
```
### Cliente
El cliente también se podría dividir en tres bloques conceptuales:
#### Bloque 1: Enganche
Aquí se engancha con el input y el display del fichero html guardándolos como constantes y se crea el websocket para establecer la conexión con el servidor.
```javascript
const display = document.getElementById('display');
const msg_entry = document.getElementById('msg_entry');

const socket = io();
```
#### Bloque 2: Recepción
En este bloque es donde se gestionan los mensajes recibidos, en éste caso diferenciando si son creados por el servidor o reenviados de los usuarios (ésta diferenciación está así para poder darle estilos para que el usuario sepa de qué tipo de comunicación se trata).
```javascript
socket.on('message', (msg) => {
    display.innerHTML += '<p>&#62;' + msg + '</p>';
})

socket.on('server_msg', (msg) => {
    display.innerHTML += '<p style="color:red">&#62;&#62;Server: ' + msg + '</p>';
})
```
#### Bloque 3: Envío
En el último bloque se gestiona el envío de mensajes o comandos, diferenciándolos teniendo en cuenta si el primer carácter es '/' y enviando los comandos como un evento.
```javascript
msg_entry.onchange = () => {
    if (msg_entry.value) {
        if (msg_entry.value[0] == '/') {
            let command = msg_entry.value.slice(1);
            socket.emit(command);
        } else {
            socket.send(msg_entry.value);
        }
        msg_entry.value = '';
    }
}
```

## Manual de usuario
Al entrar a la aplicación, lo único que tiene que hacer el cliente es en la barra de texto que está en la parte inferior. Los mensajes que envíe los leerán todos los usuarios. Los mensajes del servidor salen en rojo y los de otros usuarios en verde. También se pueden usar comandos, concretamente: 
* /help: muestra una list como esta con todos los comandos.
* /list: muestra el número de usuarios que hay conectados en ese momento.
* /hello: el servidor devuelve el saludo.
* /date: muestra fecha y hora.
En cuanto a la estética, se ha intentado que parezca una terminal 'vintage'.

![](https://github.com/jgabari/LTAW-Practicas/raw/main/P3/wiki/chat.jpg)

