# PostActions

## FYI
- Nie wiem czy, chcesz to zrobić w aktualnym PostControllerze czy jakis osobny PostActionsController. Dla mnie obojętnie, więc zdecyduj jak będzie lepiej.
- W kazdym endpoincie aktualnie zalogowanego uzytkownika musisz pobrac po sessionTokenie, czyli musisz zczytywac request header Authorization
- Upenij się, ze bedzie obsluga bledow i bedzie sprawdzac czy posty/foodlisty itp istnieja i zwracac bedzie stosowne bledy przez ErrorResponseController i odpowiedni obiekt ErrorResponse

## Actions

### Polubienie posta 
- Method: POST
- Endpoint: `post/{id}/like`
- Description: Tworzy like i dodaje go do bazy danych według naszej struktury bazy danych

### Usunięcie polubienia posta 
- **Method:** `DELETE`
- **Endpoint:** `post/{id}/like`
- **Description:** Usuwa like zalogowanego użytkownika z posta.

### Komentowanie posta 
- Method: POST
- Endpoint: `post/{id}/comment`
- Description: Tworzy komentarz i dodaje go do bazy danych według naszej struktury bazy danych
- RequestBody:
```json
{
    "comment": "content"
}
```
### Usunięcie komentarza 
- **Method:** `DELETE`
- **Endpoint:** `post/{id}/comment/{commentId}`
- **Description:** Usuwa komentarz o danym `commentId` dla zalogowanego użytkownika (jeśli jest właścicielem komentarza).

### Pobranie liczby polubien  
- Method: GET
- Endpoint: `post/{id}/likes/count`
- Description: Zwraca liczbe polubień danego posta
- Response:
```json
{
    "likes_count": 999
}
```
### Pobranie liczby komentarzy  
- Method: GET
- Endpoint: `post/{id}/comments/count`
- Description: Zwraca liczbe komentarzy danego posta
- Response:
```json
{
    "comments_count": 999
}
```
### Pobranie listy komentarzy  
- Method: GET
- Endpoint: `post/{id}/comments/`
- Description: Zwraca komentarze danego posta, chyba tez trzeba zrobic jakis DTO dla komentarzy
- Response:
```json
{
    [
        {
            "user_id": "42069",
            "content": "very nice",
            "date": "Date"
        },

        {
            "user_id": "69420",
            "content": "I dont like this one",
            "date": "Date"
        },
    ]
}
```
### Dodanie posta do foodlisty
- Method: POST
- Endpoint: `post/{id}/foodlist/{id}`
- Description: Dodaje post do foodlisty o okreslonym id, tworzenie foodlist trzeba zrobic osobno w userControllerze (chyba Filip sie tym zajmie)
- Response:
```json
{
    "status": "success",
    "message": "Post with id {id} added to foodlist with id {id}"
}
```

### Usuwanie posta z foodlisty chyba lepiej zrobic w osobnym FoodlistController/UserController (nie wiem jak sensownie to podzielic)