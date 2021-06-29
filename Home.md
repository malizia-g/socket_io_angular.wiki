![node-socket io](https://user-images.githubusercontent.com/45386801/123783431-a3583500-d8d6-11eb-966e-c4f794d8135c.jpg)

[Qui trovi una semplice spiegazione di cosa sia socket.io](https://www.nodeacademy.it/cose-socket-io-node-js/)

## Prima di cominciare rispondi a queste domande
1. A cosa serve socket.io?
2. Cos'è websocket?
3. Che differenza c'è tra socket.io e Ajax?
4. Cosa succede se il Browser non supporta websocket?

# Il progetto

Per prima cosa crea una struttura di cartelle come la seguente
> * socket-io-client (usa il comando ng new socket-io-client)
> * socket-io-server

## Il server

entra nella cartella server_socketio e inizializza il progetto e installa le librerie

> npm init
> npm i express socket.io cors

```Javascript
const express = require('express');
const app = express();
const cors = require ('cors');
app.use(cors());
const httpServer = require("http").createServer(app);
const options = { 
 cors: {
    origin: "https://4200-purple-buzzard-fxtm6ont.ws-eu08.gitpod.io",
    methods: ["GET", "POST"]
  }
};

const port = 3000;
const io = require("socket.io")(httpServer, options);

// Per ogni client connesso
io.on('connection', socket => {
    console.log('Socket: client connected');
    //Invio il messaggio ricevuto a tutti i client
    socket.on('new-message', (message) => { 
      socket.emit('resp-message', message);
      console.log(message);
    });
});

app.get('/', (req, res) => {
  res.send('Hello World!')
})

httpServer.listen(port, () => {
  console.log(`Example app listening at http://localhost:${port}`)
})
```

### Spiegone del codice
Nella prima parte si importano le librerie e si istanziano i moduli necessari
Nella sezione riportata di seguito si crea un server http
```Javascript
const httpServer = require("http").createServer(app);
```
Si specifica l'indirizzo del client che genera l'interfaccia per le richieste CORS
```Javascript
const options = { 
 cors: {
    origin: "https://4200-purple-buzzard-fxtm6ont.ws-eu08.gitpod.io",
    methods: ["GET", "POST"]
  }
};

```
Infine si passa tutto alla libreria di socket.io
```Javascript
const io = require("socket.io")(httpServer, options);
```

Nella seconda parte di codice si mette un'istanza di socketIo in ascolto di nuove connessioni

```Javascript
io.on('connection', socket => { 
    console.log('Socket: client connected'); //Logga la connessione di un nuovo client
    // Per ogni client connesso metto il server in ascolto dei messaggi con etichetta 'new-message'
    //Ogni volta che socket.io riceve un messaggio 'new-message' lo inoltra a tutti i client connessi con un messaggio di tipo 'resp-message'
    socket.on('new-message', (message) => {
      console.log(message); //logga un messaggio ricevuto
      socket.emit('resp-message', message);
    });
});
```
