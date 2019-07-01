```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        email: 'gordon_ramsey@gmail.com',
        fname: 'Gordon',
        lname: 'Ramsey',
        phone_number: '123-456-7890',
      },
      2: {
        id: 2,
        email: 'anthony_bourdain@gmail.com',
        fname: 'Anthony',
        lname: 'Bourdain',
        phone_number: '234-567-8901',
      },
      3: {
        id: 3,
        email: 'guy@gmail.com',
        fname: 'Guy',
        lname: 'Fieri',
        phone_number: '111-222-3333',
      }
    },
    restaurants: {
      1: {
        id: 1,
        name: 'Kusakabe',
        address: '584 Washington Street, San Francisco, CA 94111',
        phone_number: '415-757-0155',
        cuisine: 'Japanese',
        menu: 'https://kusakabe-sf.com/menu/',
        hours: 'Mon - Sat: 5:00pm and 10:00pm',
        dress_code: 'causal elegant',
        exec_chef: 'Mitsunori Kusakabe',
        description: 'Kusakabe is a gourmet sushi experience in San Francisco that offers diners a delicious way to taste a 
                      style of sushi they may not be familiar with. The chef at Kusakabe serves a prix fixe meal every night 
                      that features the Kaiseki style of sushi. After the meal has been served, diners may order additional 
                      fare from the a la carte menu.'
      },
      2: {
        id: 2,
        name: 'Brenda's French Soul Food',
        address: '652 Polk St San Francisco, CA 94102',
        phone_number: '415-345-8100',
        cuisine: 'Southern',
        menu: 'http://frenchsoulfood.com/dinner',
        hours: 'Monday – Tuesday: 8am – 3pm, Wednesday – Saturday: 8am – 10pm, Sunday: 8am – 8pm',
        dress_code: 'business causal',
        exec_chef: 'Chef John',
        description: 'Fresh takes on beignets, po' boys & other Big Easy bites draw crowds to this narrow but airy spot.'
      },
      3: {
        id: 3,
        name: 'The Cavalier',
        address: '360 Jessie Street San Francisco, CA 94103',
        phone_number: '415-321-6000',
        cuisine: 'British',
        menu: 'https://thecavaliersf.com/menus/',
        hours: 'Lunch: Monday-Friday 11:30am to 2:30pm, Brunch: Saturday and Sunday 10:00am to 2:30pm, Dinner: Monday - 
                Wednesday 5:30pm to 10:00pm, Thursday- Saturday 5:30pm to 11:00pm, Sunday 5:30pm to 9:00pm',
        dress_code: 'business causal',
        exec_chef: 'Jennifer Puccio',
        description: 'The Cavalier is an all-day London-inspired brasserie, located adjacent to Hotel Zetta.
                      This is the third property for restaurateur Anna Weinberg and Executive Chef Jennifer Puccio - the 
                      same team behind Marlowe and Park Tavern. Award winning San Francisco designer, Ken Fulk, revamped the 
                      interior with deep leather banquettes, polished brass, zinc and white marble, lending a posh and 
                      sultry feel.'
      }
    },
    reservations: {
      1: {
        id: 1,
        user_id: 1,
        rest_id: 1,
        time: '19:30:00',
        date: '06/07/2020'
        party_size: 2,
        occasion: 'anniversary',
        phone_number: '123-456-7890'
      },
      2: {
        id: 2,
        user_id: 2,
        rest_id: 3,
        time: '15:30:00',
        date: '06/15/2020'
        party_size: 4,
        occasion: 'birthday',
        phone_number: '234-567-8901'
      },
      3: {
        id: 3,
        user_id: 3,
        rest_id: 2,
        time: '19:00:00',
        date: '04/20/2020'
        party_size: 4,
        occasion: null,
        phone_number: '111-222-3333'
      }
    },
    reviews: {
      1: {
        id: 1,
        author_id: 1,
        rest_id: 1,
        overall: 1,
        food: 1,
        ambience: 1,
        service: 1,
        recommend: false,
        body: 'The chicken was so raw that it's still trying to cross the road (in my stomach).'
      },
      2: {
        id: 2,
        author_id: 2,
        rest_id: 3,
        overall: 2,
        food: 4,
        ambience: 2,
        service: 3,
        recommend: false,
        body: 'Don't think I'll come back again after seeing that rat.'
      },
      3: {
        id: 2,
        author_id: 3,
        rest_id: 2,
        overall: 5,
        food: 5,
        ambience: 5,
        service: 5,
        recommend: true,
        body: 'Hands down the best place I've ever been to! Must check out when you're in the city.'
      }
    },
    tags: {
      1: {
        id: 1,
        body: 'Omakase',
        review_id: 1
      },
      2: {
        id: 2,
        body: 'Special Occasion',
        review_id: 1
      },
      3: {
        id: 3,
        body: 'Good for Groups',
        review_id: 2
      },
      4: {
        id: 4,
        body: 'Tasting Menu',
        review_id: 3
      }
    },
    favorites: {
      1: {
        id: 1,
        user_id: 1,
        rest_id: 1,
      },
      2: {
        id: 2,
        user_id: 2,
        rest_id: 2,
      },
      3: {
        id: 3,
        user_id: 3,
        rest_id: 3,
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
}

```