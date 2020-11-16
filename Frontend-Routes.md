- `/ ` 
  - splash


- `/login`
  - `SessionForm` (login container)


- `/signup`
  - `SessionForm` (signup container)


- `/user/:userId`
  - `UserProfile`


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
  - `CardForm` (create card container)


- `/board/card/:cardId`
  - `CardForm` (edit card container)
  - `CommentForm`
  - `CommentIndex` (will render `CommentIndexItem`)


