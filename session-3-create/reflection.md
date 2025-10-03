### Vad är skillnaden mellan GET och POST?
Method + Headers + Body

### Varför "fields" i Airtable body?
Airtable API-struktur, alltid { fields: {...} }

### Varför 200 OK istället för 201 Created?
Airtable API-design, inte standard REST

### Kopiera-klistra mönstret:
GET kod → POST kod: Vad ändrades? (method, headers, body)

### Vad skulle UPDATE och DELETE behöva?
UPDATE: POST + record ID
DELETE: GET + record ID + DELETE method