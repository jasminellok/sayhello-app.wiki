# HTML
- ``` GET /StaticPagesController#root```

## API Endpoints

### ```users```
- ```GET /api/users/:id``` - returns user account info 
- ```POST /api/users``` - to sign up

### ```session```
- ```DELTE /api/session``` - to log out
- ```POST /api/session``` - to log in

### ```boards```
- ```GET /api/boards``` - returns all of the users boards
- ```GET /api/boards:id``` - returns a specific board
- ```POST /api/boards``` - to create new board 
- ```DELETE /api/boards:id``` - to remove board 
- ```PATCH /api/boards:id``` - to update board 

### ```lists```
(Nested under Board)
- ```GET /api/boards/:board_id/lists``` - index all the lists of a board 
- ```POST /api/boards/:board_id/lists``` - to create new list 
- ```DELETE /api/boards/:board_id/lists/:id``` - to remove list from a board 

(Not Nested)
- ```GET /api/lists/:id``` - get a specific list 
- ```PATCH /api/lists/:id``` - to update list from a board

### ```cards```
(Nested under list)
- ```GET /api/lists/:list_id/cards``` - returns all the cards of each list from a board
- ```POST /api/lists/:list_id/cards``` - to create new card for a list 

(Not Nested)
- ```DELETE /api/cards/:id``` - to remove a card from a list 
- ```PATCH /api/cards/:id``` - to update a card from a list 

### ```comments```
- ```GET /api/cards/:card_id/comments``` - returns all comments of specific card 
- ```POST /api/cards/:card_id/comments``` - to create new comment 
- ```DELETE /api/cards/:card_id/comments/:id``` - to remove a comment 
- ```PATCH /api/cards/:card_id/comments/:id``` - to update a comment 