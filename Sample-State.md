```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        email: 'gordon_ramsey@gmail.com',
        fname: 'Gordon',
        lname: 'Ramsey',
        phone_number: '(123)456-7890',
      },
      2: {
        id: 2,
        email: 'anthony_bourdain@gmail.com',
        fname: 'Anthony',
        lname: 'Bourdain',
        phone_number: '(234)567-8901',
      },
      3: {
        id: 3,
        email: 'guy@gmail.com',
        fname: 'Guy',
        lname: 'Fieri',
        phone_number: '(111)222-3333',
      }
    }
    restaurants: {
      1: {
        id: 1,
        name: 'Fig & Olive',
        address: '10 E 52nd Street',
        phone_number: '(212)319-2002',
        cuisine: 'Mediterranean'
      }
      
    }
    reservations: {
      1: {
        id: 1,
        user_id: 1,
        restaurant_id: 1,
        time: '19:30:00',
        date: '06/07/2020'
        party_size: 2,
        completed: false
      }
       
    }
    reviews: {
      1: {
        id: 1,
        author_id: 3,
        rest_id: 1,
        rating_id: 1,
        body: 'Hands down the best place I've ever been to! Must check out when you're in the city.'
      }
    }
  },
  
  ui: {
    loading: true/false
  },
  
  errors: {
    login: ["Incorrect username/password, please try again."] 
  },
  
  session: {
    session_token: '1a2b3c4d!@#$%'
}

```