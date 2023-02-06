```
{
  entities: {
    users: {
      1: {
        id: 1,
        display_name: ruby_guru
       },
      2: {
        id: 2,
        display_name: javascript_genius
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
        body: 'use "#{}" inside double quotes'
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
        voted_answerId: 1,
        direction: up
         }
       },
    solutions: {
        id: 1,
        parent_questionId: 1,
        accepted_answerId: 1
         }
       }
  },
  errors: {
    solution: ['Only the question asker can mark a solution']
      }
  session: { currentUserId: 3 } 
}
```