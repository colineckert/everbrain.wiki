```js
{
  entities: {
    users: {
      3: {
         id: 3,
         email: "gandalf@aol.com",
         full_name: "Gandalf the Grey",
         notebookIds: [5, 7, 16]
      },
      7: {
         id: 7,
         email: "strider@gmail.com",
         full_name: "Aragorn II Elessar Telcontar",
         notebookIds: [13, 21]
      }
    },
    notes: {
      3: {
        id: 3,
        title: "The One Ring",
        body: "Apparently, it's precious",
        notebookId: 5
      },
      14: {
        id: 14,
        title: "Gondor",
        body: "I miss it sometimes, but I can't be king.",
        notebookId: 21
      },
      15: {
        id: 15,
        title: "Frodo's whereabouts",
        body: "Last seen at the Prancing Pony",
        notebookId: 5
      }
    },
    notebooks: {
      5: {
        id: 5,
        name: "Research Topics",
        authorId: 5,
        noteIds: [3, 8, 32]
      },
      21: {
        id: 21,
        name: "Places",
        authorId: 7,
        noteIds: [12, 14, 30]
      },
      32: {
        id: 32,
        name: "Fellowship Members",
        authorId: 5,
        noteIds: [11, 14]
      }
    },
    tags: {
      6: {
        id: 6,
        name: "Important",
        authorId: 5
      },
      8: {
        id: 8,
        name: "Low Priority",
        authorId: 7
      }
    },
    noteTags: {
      3: {
        id: 3,
        noteId: 3,
        tagId: 6
      },
      4: {
        id: 4,
        noteId: 3,
        tagId: 8
      }
    },
    ui: {
      loading: true/false,
      modal: true/false
    },
    errors: {
      login: ["Incorrect email or password"],
      notebookForm: ["Notebook name already exists"],
      tagForm: ["Tag name already exists"],
      newAccountForm: ["An account associated with this email address already exists"]
    },
    session: { currentUserId: 7 }
  }
}
```