# HTML
- GET /StaticPagesController#root

## API Endpoints

### ### users
- GET /api/users/:id - returns user account info (username, email)
- POST /api/users - to sign up

### session
- DELTE /api/session - to log out
- POST /api/session - to log in

### boards
- GET /api/boards - returns all of the users boards
- GET /api/boards:id - returns a specific board
- POST /api/boards - to create new board 
- DELETE /api/boards:id - to remove board 
- PATCH /api/boards:id - to update board 

### lists
- GET /api/boards/:board_id/lists - returns all the lists of a board 
- POST /api/boards/:board_id/lists - to create new list 
- DELETE /api/boards/lists/:id - to remove list from a board 
- PATCH /api/boards/lists/:id - to update list from a board

### cards
- GET - returns all the cards of each list from a board
- GET - returns a specific card from a list 
- POST - to create new card for a list 
- DELETE  - to remove a card from a list 
- PATCH  - to update a card from a list 

### comments
- GET - returns all comments of specific card 
- POST - to create new comment 
- DELETE  - to remove a comment 
- PATCH  - to update a comment 