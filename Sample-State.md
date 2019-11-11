```


{
 entities:{
  users: {
    1: {
     id: 1,
     email: js56789@email.com,
     firstName: jake,
     lastName: schneider,
     photo: "https...........jpg",
     contactInfo: [*address_info*],
     emailPrefs: [true, false, false, false],
     paymentMethods: [{visa: XXXXXXXXXX}, {masterCard: XXXXXXXXXX}],
     favoriteTags: [museum, contemporary, irreverent],
     linkedAccts: [{facebook: XXXXX}, {twitter: XXXX}],
     description: null
    },
    2: {
     id: 2,
     email: bw56789@email.com,
     firstName: bobby,
     lastName: wallbanger,
     photo: "https...........jpg",
     contactInfo: [*address_info*],
     emailPrefs: [false, true, false, false],
     paymentMethods: [{amEx: XXXXXXXXXX}],
     favoriteTags: [monument, impressionism],
     linkedAccts: [{facebook: XXXXX}, {twitter: XXXX}],
     description: "Ranked first amongst Fordham's class of 2007 'ones to watch', Bobby loves to reminisce about 
        the 'what ifs' while speedily walking past art"
    }
  }, 
  events: {
   1: {
    id: 1,
    eventTitle: "Ingres-ry women at the Met",
    location: "Metropolitan Museum of Art"
    meetUpDetails: "meet by the fountain directly north of the entrance steps"
    eventDate: "3-14-2020"
    startTime: 1000
    endTime: 1330
    eventImage: "https://images.metmuseum.org/CRDImages/rl/original/DT717.jpg"
    eventDescription: "Discover the sumptuousness of Jean Auguste Dominique Ingres"
    addFaqs: true
    faqs: [{"how does one pronounce Ingres": "like ong, as in gong"}]
    organizerName: "Bobby Wallbanger"
    organizerId: 2
    organizerDescription: "Ranked first amongst Fordham's class of 2007 'ones to watch', Bobby loves to reminisce 
      about the 'what ifs' while speedily walking past art"
    socialLinkQ: false
    socialLinks:
    eventType: "museum"
    eventTopic: "painting"
    tags: ["met", "painting", "french", "museum"]
    ticket_num: 30
    ticket_price: 0
    ticket_country: USA
    ticket_currency: USD
    refund_policy: 3
    privateEvent: false
    show_remaining_tickets: false
    },
   2: {
    id: 2,
    eventTitle: "Public Works: the Dilemma of Corporate-Funded Art",
    location: "Wall Street"
    meetUpDetails: "meet by the bull statue"
    eventDate: "3-12-2020"
    startTime: 1000
    endTime: 1400
    eventImage: "https://media.npr.org/assets/img/2017/04/12/ap_17082556673260-068c3315c5701eb55a1bf0dd5bc7e31b95193fc9-s1600-c85.jpg"
    eventDescription: "Interrogate the relationship between corporations and public works"
    addFaqs: false
    faqs: []
    organizerName: "Bobby Wallbanger"
    organizerId: 2
    organizerDescription: "Ranked first amongst Fordham's class of 2007 'ones to watch', Bobby loves to reminisce 
      about the 'what ifs' while speedily walking past art"
    socialLinkQ: false
    socialLinks: []
    eventType: "cityTour"
    eventTopic: "statues"
    tags: ["downtown", "sculpture", "american", "city"]
    ticket_num: 25
    ticket_price: 0
    ticket_country: USA
    ticket_currency: USD
    refund_policy: 1
    privateEvent: false
    show_remaining_tickets: false
   },
   3: {
    id: 3,
    eventTitle: "Studio Visit with Ang Lee",
    location: "432 Varick St"
    meetUpDetails: "I will be holding an indicating sign"
    eventDate: "3-15-2020"
    startTime: 1100
    endTime: 1200
    eventImage: "https://www.google.com/url?sa=i&source=images&cd=&ved=2ahUKEwjo8qDqs9jlAhXpQ98KHQ5OC-cQjRx6BAgBEAQ&url=https%3A%2F%2Fwww.123rf.com%2Fstock-photo%2Fflower_painting.html&psig=AOvVaw3Ap55a29hZR_p8_jG-HwPb&ust=1573226571991029"
    eventDescription: "Get a look inside the process of artist Ang Lee"
    addFaqs: true
    faqs: [{"how should I act around Ang": "like a normal person"}, {"do I have to buy anything": "no, but it's encouraged"}]
    organizerName: "Bobby Wallbanger"
    organizerId: 2
    organizerDescription: "Ranked first amongst Fordham's class of 2007 'ones to watch', Bobby loves to reminisce 
      about the 'what ifs' while speedily walking past art"
    socialLinkQ: false
    socialLinks: []
    eventType: "studioVisit"
    eventTopic: "painting"
    tags: ["downtown", "soho", "painting", "american", "studioVisit", "city"]
    ticket_num: 25
    ticket_price:30
    ticket_country: USA
    ticket_currency: USD
    refund_policy: 2
    privateEvent: false
    show_remaining_tickets: true
   }
  }, 
  tickets {
    1: {
      id: 1
      event_id: 1,
      user_id: 1
    },
    2: {
      id: 2
      event_id: 1,
      user_id: 2
    }
  },
  categories {
    1: {
      id: 1
      event_id: 1
      cat_name: "museum"
    },
    2: {
      id: 2
      event_id: 2
      cat_name: "cityTour"
    },
    3: {
      id: 3
      event_id: 3
      cat_name: "studioVisit"
    }
  },
  tags {
    1: {
      id: 1
      event_id: 1
      tag_name: "museum"
    },
    2: {
      id: 2
      event_id: 1
      tag_name: "met"
    },
    3: {
      id: 3
      event_id: 1
      tag_name: "painting"
    },
    4: {
      id: 4
      event_id: 1
      tag_name: "french"
    },
    5: {
      id: 5
      event_id: 2
      cat_name: "sculpture"
    },
    6: {
      id: 6
      event_id: 2
      tag_name: "american"
    },
    7: {
      id: 7
      event_id: 2
      tag_name: "downtown"
    },
    8: {
      id: 8
      event_id: 2
      tag_name: "city"
    }
  },
  bookmarks {
   1: {
        likerId: 1,
        eventId: 3,
      }
   }
  }
 ui: { loading: true/false }
 errors: {
   login: ["Incorrect email/password combination"],
   eventForm: ["Event name cannot be blank"]
   }
 session: { currentUser: 1 }
}





```