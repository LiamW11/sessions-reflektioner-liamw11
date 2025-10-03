### Vad är skillnaden mellan curl, Postman och fetch?
Samma HTTP request, olika verktyg!

### Varför inte anropa Airtable direkt från browser?
Säkerhet: PAT skulle exponeras i frontend-kod

### Vad gör Express-servern?
Proxy: tar emot browser request → anropar Airtable → returnerar data

### Vad är "records" i Airtable response?
Array av todos. Varje record har id, fields, createdTime

### När ska jag testa i curl/Postman innan jag kodar?
ALLTID! Verifiera endpoint fungerar först.