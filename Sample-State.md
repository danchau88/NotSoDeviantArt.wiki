```javascript 
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "dchau",
        email: "dchau@gmail.com",
        title: "Hobby Doodler",
        views: 5000,
        watchers: 2350,
        favorites: [2],
        deviationIds: [1, 3]
      },
      2: {
        id: 2,
        username: "carlosbuttonup",
        email: "carlos_wears_buttonups@gmail.com",
        title: "Wearer of many shirts",
        views: 9999,
        watchers: 25,
        favorites: [1, 3],
        deviationIds: [2]
      }
		},
    deviations: {
      1: {
        id: 1,
        title: "Daniel's white vans",
        description: "The legendary white vans that have passed over (thankfully)",
	artist_id: 1,
        views: 3500,
        commentIds: [],
        favoriteCount: 69,
        imageUrl: ""
      },
      2: {
        id: 2,
        title: "My favorite shirt",
        description: "The shirt I wear every lecture for Chau",
        artist_id: 2,
        views: 9999,
        commentIds: [],
        favoriteCount: 25,
        imageUrl: ""
      }
      3: {
        id: 3,
        title: "In memory of Carlos Lecture",
        description: "The day I wore a button-up shirt for Carlos and he was not present for lecture",
        artist_id: 1,
        views: 4500,
        commentIds: [1],
        favoriteCount: 42,
        imageUrl: ""
      }
    },
    comments: {
      1: {
        id: 1,
        userId: 2,
        deviationId: 1,
        likes: 100,
        body: "Those are the cleanest vans on the block!",
        childCommentIds: [2]
      },
      2: {
        id: 2,
        userId: 1,
        deviationId: 2,
        likes: 99,
        body: "I wish he could wear that for me every day.",
        childCommentIds: [1]
      }
    },
    childComments: {
      1: {
        id: 1,
        parentId: 1,
        authorId: 2,
        likes: 30,
        body: "Shine bright like a diamond"
      },
      2: {
        id: 2,
        parentId: 2,
        authorId: 1,
        likes: 25
        body: "I am human, humans are not perfect"
      }
    },
    favorites: {
      1: {
        id: 1,
        userId: 1,
        deviationId: 2
      },
      2: {
        id: 2,
        userId: 2,
        deviationId: 1
      },
    },
    watchers: {
      1: {
        id: 1,
        watcherId: 1,
        artistIds: [1,2]
      },
      2: {
        id: 2,
        watcherId: 2,
        artistIds: [1]
      },
      3: {
        id: 3,
        watcherId: 3,
        artistIds: [2]
      }
    },
    views: {
      1: {
        id: 1,
        userId: 1,
        deviationId: 2
      },
      2: {
        id: 2,
        userId: 2,
        deviationId: 1
      },
    },
    commentLikes: {
      1: {
        id: 1,
        userId: 1,
        commentId: 2
      },
      2: {
        id: 2,
        userId: 2,
        commentId: 2
      },
      3: {
        id: 3,
        userId: 1,
        commentId: 1
      }
    },
    childCommentLikes: {
      1: {
        id: 1,
        userId: 1,
        childCommentId: 2
      },
      2: {
        id: 2,
        userId: 2,
        childCommentId: 2
      },
      3: {
        id: 3,
        userId: 2,
        childCommentId: 1
      }
    },
    views: {
      1: {
        id: 1,
        artist_id: 1,
        deviation_id: 2
      },
      2: {
        id: 2,
        artist_id: 1,
        deviation_id: 2
      },
      3: {
        id: 3,
        artist_id: 2,
        deviation_id: 3
      }
    },
    notes: {
      1: {
        id: 1,
        senderId: 1,
        recipientId: 2,
        subject: "I am inspired",
        body: "Please teach me sensei!"
      },
      2: {
        id: 2,
        senderId: 2,
        recipientId: 1,
        subject: "Not right now",
        body: "You are not ready yet young Daniel-san."
      }
    },
  },
  ui: {
  },
  errors: {
  },
  session: { currentUserId: 1 }
}
```