```
# WORK IN PROGRESS


{
  entities: {
    products:{
      1:{
         id: 1,
         title: "Glass Cup",
         description: "A cup to drink from",
         price: 10.99
      },
      2:{
         id: 2,
         title: "Beef Jerky",
         desription: "Dried meat that lasts a long time!",
         price: 20.99
      }
    },
    users: {
      11: {
        id: 11,
        username: "superman@gmail.com",       
      }
    },
    cart_items:{
         1:{
         id: 1,
         title: "Glass Cup",
         description: "A cup to drink from",
         price: 10.99
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 11 }
}
```