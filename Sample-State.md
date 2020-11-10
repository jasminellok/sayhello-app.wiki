```javascript
{

  entities: {
    users:{
        1: {
            id: 1,
            username: "jasminelok"
        },
        2: {
            id: 2,
            username: "tonychen"
        },
        3:{
            id: 3,
            username: "tahminanizam"
        }
    },
    boards: {
        1: {
            id: 1,
            title: "fullstack project",
            authorId: 1
        },
        2: {
            id: 2,
            title: "mern project",
            authorId: 2
        },
        3:{
            id: 3,
            title: "recipe app",
            authorId: 3
        }
    },
    lists: {
        1: {
            id: 1,
            title: "Backlog",
            boardId: 3
        },
        2: {
            id: 2,
            title: "In Process",
            boardId: 3
        },
        3:{
            id: 3,
            title: "Review Needed",
            boardId: 3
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
            listId: 1
        },
        2: {
            id: 2,
            title: "Add Recipe Form",
            description: "ingredients, measurements, instructions",
            deadline: {Wed Nov 11 2020 03:24:00},
            boardId: 3,
            listId: 2
        },
        3:{
            id: 3,
            title: "Git Repo",
            description: "Create Git Repo",
            deadline: {Sat Nov 07 2020 03:24:00},
            boardId: 3,
            listId: 3
        }
    }, 
    comments: {
        3:{
            id: 2,
            body: "I started doing the form, someone please review",
            cardId: 3,
            authorId: 1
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