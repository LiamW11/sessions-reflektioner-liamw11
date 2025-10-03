### 1. Vad är query parameters egentligen?
Data i URL efter ?
Key-value pairs: ?key=value&key2=value2

### 2. Vem gör filtreringen?
Backend (Airtable i detta fall)
Frontend skickar bara parametrar

### 3. Varför URL encoding?
Special characters ({}=()) kan inte vara direkt i URL
encodeURIComponent() fixar det

### 4. Hur bygger man en sökfunktion?
Input → query parameter → GET med filter → visa resultat

### 5. Är detta "avancerat"?
Nej! Det är bara GET med extra URL-parametrar!