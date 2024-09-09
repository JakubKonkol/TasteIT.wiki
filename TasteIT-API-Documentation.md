# API Documentation

## Autoryzacja

Wszystkie endpointy poza `api/v1/auth/login`, `api/v1/auth/register` i endpointem do Swaggera są zabezpieczone i wymagają nagłówka `Authorization: sessionToken`.

## Obsługa błędów

W przypadku wystąpienia błędu, każdy kontroler powinien rzucić wyjątkiem i przekierować odpowiedź do np. `ErrorController`, który zwróci błąd w następującym formacie:

```json
{
    "status": "responseCode",
    "message": "WhatHappened"
}
```

Można to osiągnąć za pomocą `@RestControllerAdvice`. Proszę, aby błędy były sensownie opisane, co ułatwi diagnozowanie problemów.

---

## PostController

### Get post by ID

- **Metoda HTTP**: `GET`
- **URL**: `/post/{id}`
- **Opis**: Zwraca szczegóły posta o podanym ID.
- **Parametry**: 
  - `id` - identyfikator posta.
- **Przykładowe żądanie**: 
```bash
curl -X GET http://localhost:8080/api/v1/post/66a2759dd651206fadfa8b9a -H "Accept: application/json"
```
- **Przykładowa odpowiedź**:
```json
{
    "postId": "66dd9307d339f20440d5b276",
    "userId": "213742069",
    "postType": "FOOD",
    "postMedia": {
        "title": "Beef Wellington",
        "description": "Very nice meal, drop like I will give u head",
        "pictures": [
            "https://www.themealdb.com/images/media/meals/vvpprx1487325699.jpg"
        ]
    },
    "createdDate": "2024-09-08T12:05:26.991+00:00"
}
```

### Get recipe by post ID

- **Metoda HTTP**: `GET`
- **URL**: `/post/{id}/recipe`
- **Opis**: Zwraca przepis dla posta o podanym ID.
- **Przykładowe żądanie**:
```bash
curl -X GET "http://localhost:8080/api/v1/post/66dd9307d339f20440d5b276/recipe -H "Authorization: sessionToken"
```
- **Przykładowa odpowiedź**:
```json
{
    "steps": {
        "1": "krok pierwszy...",
        "2": "krok drugi...",
        "3": "krok trzeci..."
    },
    "pictures": {},
    "ingredientsMeasurements": [
        {
            "ingredient": {
                "ingredientId": "66dd9302d339f20440d5b0fc",
                "name": "mushrooms",
                "description": "No description available",
                "type": "Food",
                "strength": "0",
                "imageURL": null,
                "alcohol": false
            },
            "measurement": {
                "unit": "unit",
                "value": "400g"
            }
        }
    ]
}
```

### Feed (paginacja)

- **Metoda HTTP**: `GET`
- **URL**: `/post/feed`
- **Opis**: Zwraca listę postów z paginacją.
- **Parametry**:
  - `page` - numer strony (max 20 pozycji na stronę, domyślnie).
- **Przykładowe żądanie**:
```bash
curl -X GET "http://localhost:8080/api/v1/post/feed -H "Accept: application/json"
```

### Wyszukiwanie postów po nazwie

- **Metoda HTTP**: `GET`
- **URL**: `/post/search`
- **Opis**: Wyszukuje posty na podstawie nazwy.
- **Parametry**: 
  - `query` - fraza wyszukiwania.
- **Przykładowe żądanie**:
```bash
curl -X GET "http://localhost:8080/api/v1/post/search?query=GigaBurger -H "Accept: application/json"
```

### Filtrowanie postów

- **Metoda HTTP**: `GET`
- **URL**: `/post/filter`
- **Opis**: Filtruje posty na podstawie kategorii (np. Drink, Food).
- **Parametry**:
  - `category` - jedyny obowiązkowy parametr (np. FOOD, DRINK).
  - Dodatkowe opcjonalne parametry, w zależności od wymagań.
- **Przykładowe żądanie**:
```bash
curl -X GET "http://localhost:8080/api/v1/post/filter?category=FOOD -H "Accept: application/json"
```

---

## IngredientController

### Save ingredient

- **Metoda HTTP**: `POST`
- **URL**: `/api/v1/ingredient/save`
- **Opis**: Zapisuje nowy składnik.
- **RequestBody**:
```json
{
    "name": "mushroom",
    "description": "Edible fungi",
    "type": "FOOD",
    "strength": "0",
    "imageURL": "https://example.com/image.jpg",
    "alcohol": false
}
```
- **Przykładowa odpowiedź**:
```json
{
    "message": "Ingredient saved successfully"
}
```

### Save multiple ingredients

- **Metoda HTTP**: `POST`
- **URL**: `/api/v1/ingredient/saveAll`
- **Opis**: Zapisuje wiele składników jednocześnie.
- **RequestBody**:
```json
[
    {
        "name": "mushroom",
        "description": "Edible fungi",
        "type": "FOOD",
        "strength": "0",
        "imageURL": "https://example.com/image.jpg",
        "alcohol": false
    },
    {
        "name": "chicken",
        "description": "Poultry",
        "type": "FOOD",
        "strength": "0",
        "imageURL": "https://example.com/chicken.jpg",
        "alcohol": false
    }
]
```
- **Przykładowa odpowiedź**:
```json
{
    "message": "Ingredients saved successfully"
}
```

### Get ingredient by ID

- **Metoda HTTP**: `GET`
- **URL**: `/api/v1/ingredient/{ingredientId}`
- **Opis**: Zwraca szczegóły składnika na podstawie jego ID.
- **Parametry**:
  - `ingredientId` - identyfikator składnika.
- **Przykładowa odpowiedź**:
```json
{
    "ingredientId": "123",
    "name": "chicken",
    "description": "Poultry",
    "type": "FOOD",
    "alcohol": false
}
```

### Get all ingredients

- **Metoda HTTP**: `GET`
- **URL**: `/api/v1/ingredient/getAll`
- **Opis**: Zwraca listę wszystkich składników.
- **Przykładowa odpowiedź**:
```json
[
    {
        "ingredientId": "123",
        "name": "chicken",
        "description": "Poultry",
        "type": "FOOD",
        "alcohol": false
    },
    {
        "ingredientId": "124",
        "name": "mushroom",
        "description": "Edible fungi",
        "type": "FOOD",
        "alcohol": false
    }
]
```

### Search ingredients by name

- **Metoda HTTP**: `GET`
- **URL**: `/api/v1/ingredient/search`
- **Opis**: Wyszukuje składniki na podstawie nazwy.
- **Parametry**:
  - `name` - nazwa składnika.
- **Przykładowa odpowiedź**:
```json
[
    {
        "ingredientId": "123",
        "name": "chicken",
        "description": "Poultry",
        "type": "FOOD",
        "alcohol": false
    }
]
```

### Delete ingredient by ID

- **Metoda HTTP**: `DELETE`
- **URL**: `/api/v1/ingredient/deleteById`
- **Opis**: Usuwa składnik na podstawie jego ID.
- **Przykładowa odpowiedź**:
```json
{
    "message": "Ingredient deleted successfully"
}
```

### Delete all ingredients

- **Metoda HTTP**: `DELETE`
- **URL**: `/api/v1/ingredient/deleteAll`
- **Opis**: Usuwa wszystkie składniki.
- **Przykładowa odpowiedź**:
```json
{
    "message": "All ingredients deleted successfully"
}
```

---

## AuthController

### Register user

- **Metoda HTTP**: `POST`
- **URL**: `/api/v1/auth/register`
- **Opis**: Rejestracja nowego użytkownika.
- **Parametry**: Brak
- **RequestBody**:
```json
{
    "email": "user@example.com",
    "password": "SecurePassword1!"
}
```
- **Przykładowa odpowiedź**:
```json
{
    "user_id": "abc123",
    "email": "user@example.com",
    "displayName": "John Doe",
    "bio": "Example bio",
    "createdAt": "2024-09-08T12:05:26.991+00:00"
}
```

### Login

- **Metoda HTTP**: `POST`
- **URL**: `/api/v1/auth/login`
- **Opis**: Logowanie użytkownika.
- **Parametry**: Brak
- **RequestBody**:
```json
{
    "email": "user@example.com",
    "password": "SecurePassword1!"
}
```
- **Przykładowa odpowiedź**:
```json
{
    "sessionToken": "session-token-123"
}
```

### Logout

- **Metoda HTTP**: `GET`
- **URL**: `/api/v1/auth/logout`
- **Opis**: Wylogowanie użytkownika (wymaga tokenu sesji).
- **Nagłówki**:
  - `Authorization: sessionToken`
- **Przykładowa odpowiedź**:
```json
{
    "message": "Logout successful"
}
```

---

---

## UserController

*Placeholder for future user management endpoints.*
