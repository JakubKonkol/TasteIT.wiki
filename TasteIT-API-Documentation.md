# FYI
 - Ogólnie w przykładowych odpowiedz sa jakies dziwne dane czasami np tak jak to id jest wypisywane, bo to czysty JSON skopiowany z mongo, oczywiscie my bedziemy miec mappery na DTO i bedzie git
 - wszystkie requesty http niech maja header Accept: application/json, zeby nie bylo jakis dziwnych bledow

# Autoryzacja 
Na początku zostawny wszystko publiczne, potem jak dodamy auth to zrobimy tak, że wymagany jest token w ciasteczku albo w headerze
# Obsługa błędów 
Jesli w jakimkolwiek controllerze wystapi jakis blad to niech rzuci wyjatkiem i przekieruje odpowiedz do jakiegos np ErrorController ktory zwroci odpowiedni błąd w formacie (Czyli fajnie by bylo miec klase ErrorResponse ktora ma pole status i message)
 ```json
{
    "status": "responseCode",
    "message": "WhatHappened"
}
 ```
można to zrobić np za pomocą @RestControllerAdvice. A i opisujcie jakos sensownie errory zebym wiedzial co jest grane.

# Endpoints `/api/v1/`
### Get post by id
- **Metoda HTTP**: `GET`
- **URL**: `/post/{id}`
- **Opis**: Zwraca szczegóły posta o podanym ID.
- **Parametry**: `id` - identyfikator posta.
- **Przykładowy żądanie**: `curl -X GET http://localhost:8080/api/v1/post/1 -H "Accept: application/json"`
```json 
    {
  "_id": {
    "$oid": "66a2759dd651206fadfa8b9a"
  },
  "userId": "69696969",
  "postType": "DRINK",
  "postMedia": {
    "title": "Apello",
    "description": "Very nice drink, drop a like I will give u head",
    "pictures": [
      "https://www.thecocktaildb.com/images/media/drink/uptxtv1468876415.jpg"
    ]
  },
  "recipe": {
    "steps": {
      "1": "Stirr",
      "2": "Grnish with maraschino cherry"
    },
    "ingredientsMeasurements": [
      {
        "ingredient": {
          "_id": {
            "$oid": "66a27597d651206fadfa8b42"
          },
          "name": "gin",
          "description": "Gin is a distilled alcoholic drink.",
          "type": "Drink",
          "isAlcohol": true,
          "strength": "40"
        },
        "measurement": {
          "unit": "unit",
          "value": "4 cl"
        }
      }
    ]
  },
  "createdDate": {
    "$date": "2024-07-25T15:56:13.469Z"
  },
  "_class": "pl.jakubkonkol.tasteitserver.model.Post"
}
```
### Feed (oczywiscie potem z algorytmem ale teraz niech zwroci jakies losowe pozycje)
- **Metoda HTTP**: `GET`
- **URL**: `/post/search`
- **Opis**: Zwraca liste postow, musi miec paginacje bo uzytkownik musi miec efekt infinite scroll
- **Parametry**: 
    - `page` - strona (max 20 moze? a kazda strona po 20 wyników?).
- **Przykładowy żądanie**: `curl -X GET "http://localhost:8080/api/v1/post/feed -H "Accept: application/json"`

### Wyszukiwanie postów po nazwie

- **Metoda HTTP**: `GET`
- **URL**: `/post/search`
- **Opis**: Pozwala na wyszukiwanie postów po nazwie.
- **Parametry**: `query` - fraza wyszukiwania.
- **Przykładowy żądanie**: `curl -X GET "http://localhost:8080/api/v1/post/search?query=GigaBurger -H "Accept: application/json"`

### Pobieranie informacji o składniku po ID

- **Metoda HTTP**: `GET`
- **URL**: `/ingredient/{ID}`
- **Opis**: Zwraca szczegółowe informacje o składniku o podanym ID. Ogólnie to przez cocktaildb da sie jakoś pobrać zdjecie dla każdego składnika ale nie dostajemy go w odpowiedzi serwera xD
- **Parametry**: `ID` - identyfikator składnika.
- **Przykładowy żądanie**: `curl -X GET http://localhost:8080/api/v1/ingredient/123 -H "Accept: application/json"`
- **Przykładowa odpowiedź**:
```json
{
  "_id": {
    "$oid": "66a27584d651206fadfa87d5"
  },
  "name": "chicken",
  "description": "The chicken is a type of domesticated fowl, a subspecies of the red junglefowl (Gallus gallus).",
  "type": "Food",
  "isAlcohol": false,
  "strength": "0",
  "_class": "pl.jakubkonkol.tasteitserver.model.Ingredient"
}
```
### Filtrowanie

- **Metoda HTTP**: `GET`
- **URL**: `/post/filter`
- **Opis**: Pozwala na wyszukiwanie postów po nazwie.
- **Parametry**:
    -  `category` - Drink, Food
    - Co wam przyjdzie do glowy, wazne tylko zeby reszta parametrow nie byla obowiazkowa i jedyny obowiazkowy to category
- **Przykładowy żądanie**: `curl -X GET "http://localhost:8080/api/v1/post/filter?category=FOOD -H "Accept: application/json"`
