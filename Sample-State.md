```js
{
  entities: {
    users: {
      1: {
        id: 1, 
        email: "welcome@overnote.com",
      }
    },
    notes: {
      1: {
        id: 1,
        title: "Ruby 101",
        body: "puts 'hello, word!'",
        notebookId: 1
      },
      2: {
        id: 2, 
        title: "Javascript 101", 
        body: "don't forget to put semicolon at the end",
        notebookId: 1
      },
      3: {
        id: 3, 
        title: "Piano 101",
        body: "do re mi fa so la ti do", 
        notebookId: 2
      },
      4: {
        id: 4, 
        title: "Film 101", 
        body: "Avengers assemble",
        notebookId: 2
      }
    },
    notebooks: {
      1: {
        id: 1, 
        notebookName: "Coding Classes", 
        authorId: 1
      },
      2: {
        id: 2, 
        notebookName: "Notes from Other Classes", 
        authorId: 1
      }
    },
    tags: {
      1: {
        id: 1, 
        tagName: "coding",
        authorId: 1
      }, 
      2: {
        id: 2,
        tagName: "piano", 
        authorId: 1 
      },
      3: {
        id: 3, 
        tagName: "film", 
        authorId: 1
      }
    },
    noteTags: {
      1: {
        id: 1, 
        noteId: 1,
        tagId: 1
      },
      2: {
        id: 2, 
        noteId: 2, 
        tagId:1
      },
      3: {
        id: 3, 
        noteId: 3, 
        tagId: 2
      },
      4: {
        id: 4, 
        noteId: 4, 
        tagId: 3
      },
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"], 
    notebookForm: ["This notebook name already exits"],
    tagForm: ["This tag name already exists"]
  }, 
  session: {currentUserId: 1}
}
```