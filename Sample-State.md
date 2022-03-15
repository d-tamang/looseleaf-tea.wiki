```js
{
 entities: {
       users: {
             1:  {
                   id: 1,
                   username: 'example1'
                 }
              },
  cart_items: {
             1: {
                  id: 1,
                  user_id: 1,
                  tea_id: 1
                }
              },
        teas: {
             1: {
                  id: 1,
                  name: 'example2',
                  description: 'example3',
                  size: 'S',
                  price: 15
                }
              },
     reviews: {
             1: {
                  id: 1,
                  title: 'example4',
                  body: 'example5',
                  stars: 5,
                  reviewer_id: 1,
                  tea_id: 1
                }
             },
    session: {
              currentUser: 1
             },
         ui: {
               loading: true/false,
               cartModal: true/false
             },
     errors: {
               login: ['Incorrect username/password combination'],
               reviewForm: ['Review cannot be blank']
             }
           }
}
```