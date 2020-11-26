```js
{
  entities: {
    questions: {
      1: {
        id: 1,
        title: "...",
        authorId: 11,
      },
      2: {
        id: 2,
        title: "...",
        authorId: 25,
      },
      3: {
        id: 3,
        title: "...",
        body: "...",
        authorId: 11,
        answers: [1, 2]
      }
    },
    answers: {
      1: {
        id: 1,
        questionId: 9,
        body: "...",
        authorId: 11,
      },
      2: {
        id: 2,
        questionId: 9,
        body: "...",
        authorId: 12,
      },
    },
    votes: {
      1: {
        id: 1,
        user_id : 33,
        votable_id: 2,
        votable_type: "Question",
        vote_direction: -1
        },
      2: {
        id: 2,
        user_id: 33,
        votable_id: 3,
        votable_type: "Answer",
        vote_direction: 1
      }
    },
    users: {
      11: {
        id: 11,
        username: "...",      
      },
      12: {
        id: 12,
        username: "...",
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    session: ["Incorrect username/password combination"],
    question: ["Question body cannot be blank"]
  },
  session: {
    answer: {
       currentAnswerId: 99,
       currentAnswerMode: "view"
    },
    comment: {
       currentAnswerId: 99,
       currentCommentId: 89,
       currentCommentMode: "post"
    }
    user: {currentUserId: 25}
  }
}
```