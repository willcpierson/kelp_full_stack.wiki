{
  entities: {
    users: {
      1: {
        id: 1,
        email:'demo@man.io',
        first_name: 'Demo',
        last_name: 'Man',
        zip: 12345
         },
      2: {
        id: 2,
        username:'Spooky Ghost',
        email:'spooky@scary.com',
        first_name: 'Spook',
        last_name: 'McGhoul',
        zip: 66666
         },
            },
    businesses: {
      1: {
         id: 1, 
         name: 'Freddy's Fish Town',
         phone_number: '123-456-7899',
         website: 'www.hello.com',
         zip: 12345,
         street_address: '123 Apple Drive',
         city: 'New York',
         state: 'NY',
         lat: 70.2143524564,
         lng: 78.1242356524,
         business_type: 'Aquarium'
         },
            },
    reviews: {
      1: {
         id: 1, 
         body: 'I love the swordfish!',
         business_id: 1,
         user_id: 2
         },
  },
  session: {
     currentUser: 1,
  },
}