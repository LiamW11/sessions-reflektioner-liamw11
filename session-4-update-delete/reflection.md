### Felsökningsstrategi:
1. Felmeddelande säger vad?
2. Kolla F12 Network tab - Vilken status code? Request correct?
3. Testa i Postman först - Fungerar det där?
4. curl verbose (-v) - Se exakt vad som skickas
5. console.log() - Logga ID, body, response

### CRUD-mönstret:
- CREATE (POST) - ingen ID, bara body
- READ (GET) - ingen body
- UPDATE (PATCH) - ID + body
- DELETE (DELETE) - bara ID

**Alla är variationer på samma tema!**