```js
{
 entities: {
       users: {
             1: {
                  id: 1,
                  first_name: "Demo",
                  last_name: "User",
                  email: 'example1'
                }
              },
  cartItems: {
             1: {
                  id: 1,
                  userId: 1,
                  teaId: 1,
                  price: 15,
                  size: "Small"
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
                  reviewerId: 1,
                  teaId: 1
                }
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
```