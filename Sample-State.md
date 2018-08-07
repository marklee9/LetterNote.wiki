```js
{
  entities: {

    users: {
      1: {
        id: 1,
        username: "peterparker",
        notebookIds: [1,4]
      },
      2: {
        id: 2,
        username: "tonystark",
        notebookIds: [2,3]
      }
    },

    notebooks: {
      1: {
        id: 1,
        title: "Webshooter",
        userId: 1,
        noteIds: [1,5]
      },
      2: {
        id: 2,
        title: "Suit Parts",
        userId: 2,
        noteIds: [2,3]
      },
      3: {
        id: 3,
        title: "Jarvis AI",
        userId: 2,
        noteIds: [4]
      },
      4: {
        id: 4,
        title: "Web formula",
        userId: 1,
        noteIds: [6]
      }
    },

    notes: {
      1: {
        id: 1,
        title: "Improvements",
        body: "I need to improve my webshooter!",
        userId: 1,
        notebookId: 1,
        tagIds: [1]
      },
      2: {
        id: 2,
        title: "Flight Stabilizer",
        body: "didn't balance the weight properly",
        userId: 2,
        notebookId: 2,
        tagIds: [2,4]
      },
      3: {
        id: 3,
        title: "Thrust Capacity",
        body: "1% was too much...",
        userId: 2,
        notebookId: 3,
        tagIds: [2,4]
      },
      4: {
        id: 4,
        title: "Jarvis AI",
        body: "At your service sir",
        userId: 2,
        notebookId: 3,
        tagIds: [2,3]
      },
      5: {
        id: 5,
        title: "Web ideas",
        body: "taser web, web grenade...",
        userId: 1,
        notebookId: 1,
        tagIds: [1]
      },
      6: {
        id: 6,
        title: "Secret formula",
        body: "Spider silk: 3,142 Newtons...",
        userId: 1,
        notebookId: 4,
        tagIds: [1,5]
      }
    },

    tags: {
      1: {
        id: 1,
        name: "spiderman"
      }
      2: {
        id: 2,
        name: "MarkIII"
      }
      3: {
        id: 3,
        name: "Jarvis"
      }
      4: {
        id: 4,
        name: "Failures"
      }
      5: {
        id: 5,
        name: "super secret"
      }
    },

    tagings: {
      1: {
        id: 1,
        tagId: 1,
        noteId: 1
      }
      2: {
        id: 2,
        tagId: 1,
        noteId: 5,
      }
      3: {
        id: 3,
        tagId: 2,
        noteId: 2,
      }
      4: {
        id: 4,
        tagId: 2,
        noteId: 3,
      }
      5: {
        id: 5,
        tagId: 2,
        noteId: 4,
      }
      6: {
        id: 6,
        tagId: 3,
        noteId: 4,
      }
      7: {
        id: 7,
        tagId: 4,
        noteId: 2,
      }
      8: {
        id: 8,
        tagId: 4,
        noteId: 3,
      }
      9: {
        id: 9,
        tagId: 5,
        noteId: 6,
      }
    },
  

  ui: {
    navBar: true/false,
    notesBar: true/false,
    notebooksBar: true/false,
    tagsBar: true/false
  },

  session: { currentUserId: 1 },

  errors: {
    login: ["Incorrect username/password. Please try again."],
    notes: ["Title can't be blank."],
    notebooks: ["Notebook must have title."],
    tags: ["Tag name can't be blank."]
  }
}
```