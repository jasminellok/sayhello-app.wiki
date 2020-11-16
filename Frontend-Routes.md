- `/ ` 
  - splash


- `/login`
  - `SessionForm` (login container)


- `/signup`
  - `SessionForm` (signup container)


- `/user/:userId`
  - `UserIndex`


- `/boards` 
  - `BoardIndex` (will render `BoardIndexItem`) 
  - `BoardForm`


- `/board/:boardId`
  - `BoardsIndexItem` 
  - `BoardEdit`
  - `ListIndex` (will render `ListIndexItem`)
  - `MemberIndex` (will render `MemberIndexItem`)
  - `CardIndex` (will render `CardIndexItem`)
  - `ListForm`
  - `CardForm` (signup container)


- `/board/card/:cardId`
  - `CardForm` 
  - `CardIndexItem` 
  - (Can edit card and add comments)

