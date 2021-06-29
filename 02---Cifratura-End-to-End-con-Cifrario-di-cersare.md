![image](https://user-images.githubusercontent.com/45386801/123817230-43728600-d8f8-11eb-9fb7-adb9b6ea1eeb.png)

# Il cifrario di Cesare usato nella cifratura end to end

## Spiegone
Sappiamo  che ogni carattere può essere visto come un intero (il suo codice ascii).
 
Ogni casella del nostro char array conterrà un numero tra 65 e 90 se la lettera è maiuscola
Oppure tra 97 e 122 se la lettera è minuscola
 
Per ottenere il carattere cifrato sarà sufficiente sommare l’offset a tutti i caratteri dell’array
 
es: 
`let newChar = String.fromCharCode(charCode + offset)`

### Crea un nuovo servizio chiamato cesar

```Typescript 
import { Injectable } from '@angular/core';
@Injectable()
export class CesarService {
    decode(encoded:string, offset:number) : string
    {
        //... Metodo da terminare
        return encoded;
    }
 
    encode(toEncode:string, offset:number) : string
    {
  	  //Trasformo la stringa in un array di carateri
        let charArray = Array.from(toEncode); 
        let encodedArray = [];
        for (const char of charArray) {
            //Estraggo da ogni carattere il codice ascii
            let charCode = char.charCodeAt(0); 
            //Modifico il codice ascii e lo salvo in un carattere
            let newChar = String.fromCharCode(charCode + offset) 
            encodedArray.push(newChar);
        }
        //Trasformo l'encoded array in una stringa
        return encodedArray.join('');
    }
} 
```

Aggiungi ai providers del file app.module.ts il nuovo servizio

`providers: [SocketService, CesarService]`

## Esercizio
1. Modifica il metodo sendMessage del file app.component.ts in modo che invii il messaggio cifrato

```Typescript
 sendMessage(message: HTMLInputElement) {
    let encoded = this.cesarService.encode(message.value, 10);
    this.socketService.sendMessage(encoded);
    //console.log("sent: " + message.value)
    message.value="";
  }
```

![loading4](https://user-images.githubusercontent.com/45386801/123818315-2be7cd00-d8f9-11eb-80af-2a461691db87.gif)

2. Nell’esempio la chiave di cifratura è fissa, fai in modo che possa essere inserita in una casella di testo

![loading2](https://user-images.githubusercontent.com/45386801/123818452-48840500-d8f9-11eb-90d4-e444e174bbf5.gif)

3. Verifica che se le chiavi inserite sono diverse, il messaggio non viene decifrato

![loading4](https://user-images.githubusercontent.com/45386801/123818521-589be480-d8f9-11eb-94be-3b1b74bbcf40.gif)



