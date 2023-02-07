```
{
  entities: {
    users: {
      1: {
        id: 1,
        displayName: ruby_guru,
        email: rubyguru47@aol.com
       },
      2: {
        id: 2,
        displayName: javascript_genius,
        email: jgenius@msn.com
       }
      },
    questions: {
      1: {
        id: 1,
        askerId: 2,
        title: 'How to String Interpolate in Ruby?',
        body: 'How do I string interpolate in Ruby?'
         }
       },
    answers: {
      1: {
        id: 1,
        answer_authorId: 1,
        body: 'use "#{}" inside double quotes',
        questionId: 1
         }
       }, 
    comments: {
      1: {
        id: 1,
        commenterId: 1,
        body: 'Thank you so much!',
        parent_questionId: 1
         }
       }
    votes: {
      1: {
        id: 1,
        voterId: 2,
        votedAnswerId: 1,
        direction: up
         }
       },
    solutions: {
        id: 1,
        parentQuestionId: 1,
        acceptedAnswerId: 1
         }
       }
  },
  errors: {
    solution: ['Only the question asker can mark a solution']
      }
  session: { currentUserId: 3 } 
}
```