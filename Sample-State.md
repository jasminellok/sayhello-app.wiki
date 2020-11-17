```javascript
{

  entities: {
    users:{
        1: {
            id: 1,
            fullName: "jasmine lok"
            email: "jasminelok@gmail.com"
        },
        2: {
            id: 2,
            fullName: "tony chen"
            email: "tonychen@gmail.com"
        },
        3:{
            id: 3,
            fullName: "tahmi nanizam"
            email: "tahminanizam@gmail.com"
        }
    },
    boards: {
        3:{
            id: 3,
            title: "recipe app",
            description: "recipe app holding all our favorite recipes and will generate a grocery list for us",
            authorId: 3,
            listIds: [1,2,3]
        }
    },
    lists: {
        1: {
            id: 1,
            title: "Backlog",
            boardId: 3,
            ordId: 1,
            cardIds: [1,2,3]
        },
        2: {
            id: 2,
            title: "In Process",
            boardId: 3,
            ordId: 2

        },
        3:{
            id: 3,
            title: "Review Needed",
            boardId: 3,
            ordId: 3
        }
    },
    cards: {
        1: {
            id: 1,
            title: "Generate Grocery List",
            description: "button to generate grocery, select recipes to generate grocery list, 
            should have measurements added",
            deadline: {Mon Nov 09 2020 03:24:00},
            boardId: 3,
            listId: 1,
            cardOrd: 1,
            commentIds: []
        },
        2: {
            id: 2,
            title: "Add Recipe Form",
            description: "ingredients, measurements, instructions",
            deadline: {Wed Nov 11 2020 03:24:00},
            boardId: 3,
            listId: 2,
            cardOrd: 1,
            commentIds: [1]
        },
        3:{
            id: 3,
            title: "Git Repo",
            description: "Create Git Repo",
            deadline: {Sat Nov 07 2020 03:24:00},
            boardId: 3,
            listId: 3,
            cardOrd: 1,
            timeStamp: {Mon Nov 09 2020 03:24:00}
        }
    }, 
    comments: {
        3:{
            id: 2,
            body: "I started doing the form, someone please review",
            cardId: 3,
            authorId: 1
            commentIds: [1]
        }
    }
  },

  ui: {
  },

  errors: {
    login: ["Invalid username or password"],
  },

  session: { 
    currentUserId: 1
  }

} 
```