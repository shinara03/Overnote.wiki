```
{
  entities: {
    users: {
      1: {
        id: 1, 
        email: welcome@overnote.com
      }
    },
    notes: {
      1: {
        id: 1,
        title: "Ruby 101",
        body: "puts 'hello, word!'",
        authorId: 1
      },
      2: {
        id: 2, 
        title: "Javascript 101", 
        body: "don't forget to put semicolon at the end",
        authorId: 1
      },
      3: {
        id: 3, 
        title: "Piano 101",
        body: "do re mi fa so la ti do", 
        authorId: 1
      },
      4: {
        id: 4, 
        title: "Film 101", 
        body: "Avengers assemble",
        authorId: 1
      }
    },
    notebooks: {
      1: {
        id: 1, 
        notebookName: "Coding Classes", 
        authorId: 1,
        noteId: [1, 2]
      },
      2: {
        id: 2, 
        notebookName: "Notes from Other Classes", 
        authorId: 1, 
        noteId: [3, 4]
      }
    },
    tags: {
      1: {
        id: 1, 
        tag_name: "coding",
        authorId: 1, 
        noteId: [1, 2]
      }, 
      2: {
        id: 2,
        tag_name: "piano", 
        authorId: 1, 
        noteId: [3]
      },
      3: {
        id: 3, 
        tag_name: "film", 
        authorId: 1, 
        noteId: [4]
      }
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