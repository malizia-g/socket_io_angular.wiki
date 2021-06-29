![maxresdefault](https://user-images.githubusercontent.com/45386801/123833654-dd412f80-d906-11eb-970e-cc5b64e47295.jpg)

Continua il progetto precedente
Sul client Angular installa la libreria Crypto-Js https://www.npmjs.com/package/crypto-js

> * npm install crypto-js
> * npm install @types/crypto-js

Crea il servizio crypto.service.ts (e ricorda di aggiungerlo ai provider)
Il servizio cripta usando la libreria crypto-js

```Typescript
import { Injectable } from '@angular/core';
import * as Crypto from 'crypto-js';

@Injectable()
export class CryptoService {
    decodeDes(encoded:string, desKey: string) : string
    {
        return Crypto.TripleDES.decrypt(encoded, desKey).toString(Crypto.enc.Utf8);
    }

    encodeDes(toEncode:string, desKey : string) : string
    {
        return Crypto.TripleDES.encrypt(toEncode, desKey).toString();
    }
}
```
aggiungi il provider all'app.module.ts e importa il Modulo Forms

```Typescript
...
imports: [
    BrowserModule,
    SocketIoModule.forRoot(config),
    FormsModule  //<-Importa questo modulo
  ],
  providers: [SocketService, CesarService, CyptoJsService],
...
```
### Modifica l'app.component.html
```Html
<!--Ad ogni evento keyup aggiorna la chiave di cifratura-->
<input  (keyup)="setKey(key)" #key/> actual key: {{key.value}}

<hr>

<!--Questa form usa dei radio button con i template driven form di Angular per scegliere l'algoritmo di cifratura-->
<form #myForm="ngForm" (submit)="sendMessage(myForm.value)" novalidate>
    <div>
       <input id="cesar" type="radio" value="cesar" name="messageType" ngModel>
       <label  for="cesar">Cesar</label>
    </div>

    <div>
       <input id="t-des" type="radio" value="t-des" name="messageType" ngModel>
       <label for="t-des">Triple Des</label>
    </div>

    <input type="text" id="message"  [(ngModel)]="message" name="message">

    <button type="submit" >Encrypt</button>
 </form><!-- Form ends -->

 <hr>

<div *ngFor = "let message of messageList">
  {{message}}
</div>
```

### Inviare il tipo di cifratura insieme al messaggio

Come puoi vedere in questa form ci sono 3 input (due radio e un text) i due radio hanno nome messageType mentre il text ha nome message
 
Questo ci permette di ricevere e inviare dati nel nostro componente che avranno questo formato
`{"messageType":"t-des","message":"messaggio di prova"}`

Oppure
`{"messageType":"cesar ","message":"messaggio di provaa"}`

 
Creiamo quindi un’interfaccia che rappresenta questo tipo di json nel file form.data.model.ts

````Typescript
export interface FormData
{
    messageType : string;
    message : string;
}
 
````
 

### Modifica il metodo sendMessage come segue

```Typescript
 //il metodo gestisce l'invio di un messaggio chimando la funzione send message
  sendMessage(formData: FormData) {
    console.log("form input: " + JSON.stringify(formData));

    let encoded: FormData = formData; //Preparo una variabile da criptare
    switch (formData.messageType) {
      //Se il tipo di messaggio è cesar allora cripto con cesarService
      case "cesar":
        encoded.message = this.cesarService.encode(formData.message, Number(this.key));
        break;
      //Se il tipo di messaggio è t-des allora cripto con cryptoService.encodeDes
      case "t-des":
        encoded.message = this.cryptoService.encodeDes(formData.message, this.key);
        break;
    }
    //Invio il messaggio cifrato
    this.socketService.sendMessage(JSON.stringify(encoded));

    this.message = "";

  }
```

### Testa l'applicazione
Come puoi vedere si ricevono i dati dalla Form (puoi vedere il formato sulla console), si controlla il tipo e si cripta con il servizio scelto

***

## Ricevere messaggi

Aggiungi un'attributo message e crea il metodo decodeData
```Typescript
decodeData = (messageData: string) => {
    let received: FormData = JSON.parse(messageData);
    console.log("messagereceived: " + JSON.stringify(received))

    switch (received.messageType) {
      case "cesar":
        received.message = this.cesarService.decode(received.message, Number(this.key));
        break;

      case "t-des":
        received.message = this.cryptoService.decodeDes(received.message, this.key);
        break;
    }

    this.messageList.push("messaggio cifrato: " + messageData + " messaggio decifrato " + JSON.stringify(received));

  }
```

modifica il metodo ngOnInit come segue per decodificare i messaggi in arrivo
```Typwscript
ngOnInit() {
    this.socketService.getMessagesObservable().subscribe(this.decodeData);
}
```

***

### Rispondi alle seguenti domande
1. Per quale ragione è necessario inviare il tipo di cifratura utilizzato?
2. Per quale ragione non inviamo anche la chiave?

*** 

### Esercizio aggiuntivo
Testa altri algoritmi di cifratura disponibili con crypto-js (ad esempio l'AES)