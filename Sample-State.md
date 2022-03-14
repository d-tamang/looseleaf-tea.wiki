```js
{
  entities: {
      users: {
           1: {
               id: 1,
               username: 'example1',
               email: 'example2',
               password_digest: 'example3',
               session_token: 'example4',
               cart_id: 1,
               reviews: [1, 2, 3, etc]
              }
            },
     carts: {
          1: {
              id: 1,
              user: 1,
              teas: [1,2,3, etc],
              }
            },
      teas: {
          1: {
              id: 1,
              name: 'example5',
              description: 'example6',
              size: 'S',
              price: 15,
              cart_id: [1],
              review_id: [1, 2, 3, etc]
             }
            },
   reviews: {
             id: 1,
             title: 'example7',
             body: 'example8',
             stars: 5,
             reviewer_id: 1,
             tea_id: 1
             },
    session: {
             currentUser: 1
             },
         ui: {
             1: {
                 loading: true/false,
                 cart_modal: true/false,
                }
             },
     errors: {
             login: ["Incorrect username/password combination"],
             reviewForm: 'Review cannot be blank.'
             }
            }
}
```