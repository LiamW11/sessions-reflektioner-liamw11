# Session 1 Reflektion

## 💭 Efter Session 1

**Datum:** ****\_\_\_****  
**Tidsåtgång:** ****\_\_\_****

---

## 1. Vad fungerade bra?

Vilken testmetod kändes mest naturlig?

- [X] curl/PowerShell
- [ ] Postman
- [ ] Browser (fetch)

**Varför?**

Jag tyckte curl var den mest naturliga eftersom man får en snabb och tydlig respons med hjälp av jq. Postman är liknande och bra även det men att behöva öppna ett extern program och skapa nya requests känns mindre flitigt än curl.

## 2. Vad var svårt?

Kryssa för utmaningar du stötte på:

- [ ] Installera dependencies (npm install)
- [ ] Förstå ES6 import/export syntax
- [ ] Express routing (`app.get`, `app.post`)
- [X] curl syntax (särskilt JSON i CMD)
- [ ] Fetch API i JavaScript
- [ ] Förstå skillnaden mellan GET och POST
- [ ] express.static för att servera HTML
- [ ] Annat: **********\_\_\_**********

**Beskriv en utmaning:**
Att förstå allt detta:
```cmd
curl -X POST http://localhost:3000/echo ^
  -H "Content-Type: application/json" ^
  -d "{\"test\": \"hej\"}"
```

**Hur löste du den?**

Jag bad claude förklara vad detta gjorde och ställde följdfrågor ifall det var någonting annat jag inte förstodd eller ville förstå bättre.

## 3. Vad lärde du dig?

### **Hur vet du att servern lever?**
Du kan kolla ifall du får något meddeledande tillbaka när du startar servern genom app.listen och console.log.

### **Vad är skillnaden mellan GET och POST i praktiken?**
GET används för att hämta data från en server
POST används för att skicka data till en server.

### **Varför servera HTML från Express istför att öppna direkt?**

Express gör application mer levande genom att kunna hämta, uppdatera, redigera och ta bort istället för att bara servera en statisk fil.

## 4. Hur skulle du förklara för någon annan?

**"Först gör jag..."**

Skriv ner stegen för att sätta upp en minimal server:

1. Först skapar jag en ny mapp där jag vill arbeta.
2. Sedan så öppnar jag cmd för att kunna installera det som behövs för att driva en server.
3. Skriv först in "cd "namn-på-mapp"" för att ladda ned på rätt ställe sedan "npm install express dotenv" för att ladda ned det som kommer driva servern.
4. Skriv sedan in "code ." för att ta dig in i vs code och skapa en index.html samt en server.js fil.
5. I index skriver du "html 5" sedan trycker på enter och i server.js börjar du med att importera det som krävs för att driva servern med "import express from "express"" och import "dotenv/config".
Sedan skapar du en variable som servern ska byggas på, exempelvis "const app = express();"
6. Efter variabeln är definerad så kan den användas för att driva serverfunktioner och då börjar jag med "app.use(express.static("public"));" för att låta besökera kunna bli serverade de webbfiler jag vill att de ska kunna se, såsom index. Efter detta skriver jag "app.use(express.json());" vilket låter servern förstå den JSON-data som skickas till den.
7. Avslutningsvis skriver jag "app.listen(3000, () => {
  console.log(Lyssnar på port 3000);
});" vilket gör så att servern kan dra igång och att jag får ett meddelande när den dras igång.
---

## 5. AI-insikter

**Vad frågade du Claude/AI om?**
Jag frågade claude om en post request med curl och vad några av express funktionerna gjorde.
**Fick du användbar förklaring?**

- [X] Ja, förstår nu
- [ ] Delvis
- [ ] Nej, fortfarande förvirrad

**MDN-länkar som hjälpte:**

---

## 6. Valfri: Egen reflektion

Någonting du funderade på? Aha-upplevelse? Frustration?

---

**Bra jobbat! Spara denna fil! **
