### Rutas

* Seguir a un usuario:
  * Path: `/twitter-uala/user/{user_id}/follow`
  * Método HTTP: `POST`
  * Body:  
  
  ```json 
      {
        "user_id": "id user to follow"
      }
  ```
    
    Posibles códigos de respuesta:
    
    * `200` OK -> Satisfactorio.
    
    * `400` Bad Request -> Cuando el formato del id en el body es inválido.

    * `500` Internal error -> Cuando hay algún error interno.

---

* Publicar un Tweet:
  * Path: `/twitter-uala/user/{user_id}/publish`
  * Método HTTP: `POST`
  * Body:  
  
  ```json 
      {
        "content": "content of the tweet"
      }
  ```
    
    Posibles códigos de respuesta:
    
    * `200` OK -> Satisfactorio.
    
    * `500` Internal error -> Cuando hay algún error interno.

---

* Ver Timeline:
  * Path: `/twitter-uala/user/{user_id}/timeline`
  * Método HTTP: `GET`
    
    Posibles códigos de respuesta:
    
    * `200` OK -> Satisfactorio.
    
    * `500` Internal error -> Cuando hay algún error interno.
  *Body respuesta:
  ```json 
      {
        "tweets": [
                   {
                    "user_id": "123",
                    "content": "tweet content"
                   }
                  ]
      }
  ```

