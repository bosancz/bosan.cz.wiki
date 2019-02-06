## Autentizační JWT tokeny

TODO: Aktualizovat, přidat cookies

Autentizace klientské aplikace se serverem je prováděna pomocí [JWT tokenů](https://jwt.io). Tyto tokeny obsahují následující data a jsou podepsané HMAC SHA256 pomocí klíče uloženého v konfiguraci.
```javascript
{
  "_id": "kopec", // id uživatele
  "roles": [ "clen", "vedouci", "revizor", "spravce" ], // role
  "iat": 1537356913, // datum a čas vytvoření
  "exp": 1537360513 // datum a čas platnosti
}
```
Každý request, kromě requestů pro které stačí role `guest`, musí obsahovat hlavičku s tokenem.

#### Vzorový token
Tento vzorový token si můžete ověřit na [jwt.io](https://jwt.io), byl podepsán klíčem "heslo_pro_wiki".

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiJrb3BlYyIsInJvbGVzIjpbImNsZW4iLCJ2ZWRvdWNpIiwicmV2aXpvciIsInNwcmF2Y2UiXSwiaWF0IjoxNTM3MzU2OTEzLCJleHAiOjE1MzczNjA1MTN9.sxgXftCLvsjnfhuucsJCdl-3WAjZUktIYlWR9dLZc6g
```

#### Vzorová hlavička
```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiJrb3BlYyIsInJvbGVzIjpbImNsZW4iLCJ2ZWRvdWNpIiwicmV2aXpvciIsInNwcmF2Y2UiXSwiaWF0IjoxNTM3MzU2OTEzLCJleHAiOjE1MzczNjA1MTN9.sxgXftCLvsjnfhuucsJCdl-3WAjZUktIYlWR9dLZc6g
```

Při zpracování requestu je vždy ověřen podpis a časová platnost tokenu. Následně je dle rolí vyhodnoceno povolení k danému requestu.

## Způsoby získání tokenu

### Přihlášení přes login a heslo

Každý účet má login (```user._id```) a heslo (```user.password```). Hesla jsou hashovaná pomocí [bcrypt.js](https://github.com/dcodeIO/bcrypt.js). Přihlášení probíhá přes endpoint ```POST /api/login``` a po úspěšném přihlášení je vygenerován JWT token, který je odeslán klientovi. Ten je poté použit pro autentizaci dalších requestů. Token má krátkou životnost a proto je potřeba ho obnovovat.

### Zaslání tokenu na e-mail

Odeslání přihlašovacího odkazu na e-mail je vyvoláno na endpointu ```POST /api/login/sendlink```. Odkaz se odešle na email spojený s účtem a obsahuje token platný jednu hodinu, který lze přímo použít k autentizaci dalších requestů. Například k nastavení nového hesla.

### Přihlášení přes GSuite

Po kliknutí na tlačítko Přihlásit přes Bošánovský mail je spuštěno přihlášení přes Google API. Jakmile se uživatel přihlásí do svého účtu, dostaneme Google id_token, který je odeslán na server. Na serveru je podpis tokenu ověřen pomocí veřejných klíčů Google a následně spárován pomocí e-mailu (```user.email```) k bošánovskému účtu. Poté je vydán JWT token, který se používá pro autentizaci dalších requestů.

### Obnovení tokenu

Probíhá přes endpoint ```GET /api/login/renew```. Pokud je dodán platný token, je obratem vydán nový s novou platností.

## Invalidace tokenů

V současnosti není implementován způsob invalidace jednotlivých tokenů. V případě incidentu lze invalidovat všechny tokeny naráz změnou podepisovacího klíče. Vydané tokeny pak neprojdou ověřením podpisu.