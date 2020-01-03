{
  entities: {
    questions: {
      1: {
        id: 1,
        title: "What is the biggest rock?"
        body: "I don't know the answer",
        authorId: 11,
        answerIds: [4,3,1]
      },
      2: {
        id: 2,
        title: "How is babby formed?"
        body: "how is babby formed?",
        authorId: 25,
        answerIds: [6,8,10]
      },
      3: {
        id: 3,
        title: "Who shot JR?"
        body: "my dad keeps asking me this",
        authorId: 3,
        answerIds: [78,32,5]
      }
    },
    users: {
      11: {
        id: 11,
        username: "socrates",
        authoredQuestionIds: [1]    
      },
      25: {
        id: 25,
        username: "lao tzu",
        authoredChirpIds: [2,3]
      }
    },
    answers: {
      1: {
        id: 1,
        body: "it was Kristen Shepherd",
        authorId: 4,

        answerIds: [4,3,1]
      },
      2: {
        id: 2,
        title: "How is babby formed?"
        body: "how is babby formed?",
        authorId: 25,
        answerIds: [6,8,10]
      },
    }
    chirpLikes: {
      10: {
        likerId: 11,
        chirpId: 1,
      },
      11: {
        likerId: 25,
        chirpId: 1,
      },
      12: {
        likerId: 25,
        chirpId: 3,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}