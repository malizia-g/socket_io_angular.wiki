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

> * npm init
> * npm i express socket.io cors

```Javascript
const express = require('express');
const app = express();
const cors = require ('cors');
app.use(cors());
const httpServer = require("http").createServer(app);
const options = { 
 cors: {
    origin: "INDIRIZZO_DEL_SERVER_INTERFACCIA oppure *",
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
  console.log(`Example app listening ...`)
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
    origin: "INDIRIZZO_DEL_SERVER_INTERFACCIA oppure *",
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

## Il Client
per il client Angular useremo la seguente libreria: [https://www.npmjs.com/package/ngx-socket-io](https://www.npmjs.com/package/ngx-socket-io)

`npm install ngx-socket-io` per l'installazione

> file: app.module.ts 
Importiamo ngx-socket-iot
```Typescript
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';

import { AppComponent } from './app.component';

import { SocketIoModule, SocketIoConfig } from 'ngx-socket-io';
import { ChatService } from './chat-service.service';

//Qui si dichiara la configurazione di Socket.io
const config: SocketIoConfig = {
  url: 'TUO_URL',
  options: {},
  /*options: { transports: ['websocket', 'polling', 'flashsocket'] } <- da provare nel caso dia problemi CORS */
};

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    SocketIoModule.forRoot(config) //Aggiungi SocketIo tra le librerie
  ],
  providers: [ChatService],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

### Crea un servizio chat.service.ts

```Typescript

import { Injectable } from '@angular/core';
import { Socket } from 'ngx-socket-io';
import { map } from 'rxjs/operators';
import { Observable } from 'rxjs';

@Injectable()
export class ChatService {
  constructor(private socket: Socket) {}

  //Qui viene emesso un nuovo messaggio con etichetta 'new-message'
  sendMessage(msg: string) {
    this.socket.emit('new-message', msg);
  }

  //Qui viene generato un Observable che sta in ascolto dei messaggi di tipo 'resp-message'
  getMessagesObservable() : Observable<string> {
    return this.socket.fromEvent('resp-message');
  }
}

````


### Modifica il file app.component.ts

```Typescript

import { Component } from '@angular/core';
import { ChatService } from './chat-service.service';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  messageList:  string[] = [];

  constructor(private socketService: ChatService) {
  }

  //All'avvio il componente si sottoscrive al servizio che riceve messaggi
  ngOnInit() {
    this.socketService.getMessagesObservable()
      .subscribe((message: string) => {
        //Ogni volta che arriva un messaggio lo si aggiunge a una lista
        this.messageList.push(message);
        console.log("messagereceived: " + message)
      });
  }

  //il metodo gestisce l'invio di un messaggio chimando la funzione send message
  sendMessage(message: HTMLInputElement) {
    this.socketService.sendMessage(message.value);
    console.log("sent: " + message.value)
    message.value="";
  }
}
```
### Modifica il file app.component.html
```Html
<input  (keyup)="$event.keyCode == 13 && sendMessage(message)" #message/>
<button (click)="sendMessage(message)">Send Message</button>

<div *ngFor = "let message of messageList">
  {{message}}
</div>
```

# Esercizio
Testa l’applicazione e verifica che il client si connetta al server (ricorda di impostare tutti gli url correttamente)

![spiega_socketio](https://user-images.githubusercontent.com/45386801/123813506-41f38e80-d8f5-11eb-8d0d-0a80273d9231.jpg)

# Rispondi alle seguenti domande riguardo al client

5. Come si manda un messaggio con l’oggetto Socket?
6. Per quale ragione ho indicato il tipo di messaggio con ‘new-message’?
7. Per quale ragione la funzione socket.fromEvent ritorna un Observable?
8. Per quale ragione l’evento che aspetto è di tipo ‘resp-message?’

# Rispondi alle seguenti domande riguardo al server

9. Cosa va specificato nel parametro origin tra le opzioni cors?
10. Cosa riceve come parametro la funzione io.on(....) ?
11. cosa riceve come parametro la funzione socket-on (...)?

# Testa l'applicazione con un compagno
![sbatta](https://user-images.githubusercontent.com/45386801/123815671-f4782100-d8f6-11eb-8a7a-591ebc17406c.jpg)

