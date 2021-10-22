``` javascript
{
    entities: {
        users: {
            1: {
              
                id: 1,
                first_name: "Sophie",
                last_name: "Roberts",
                email: "sophier@mail.com",
                business_id: 1
            },
            2: {
                id: 2,
                first_name: "Dan",
                last_name: "Bee",
                email: "danb@mail.com",
                review_id: [1, 3]
            },
            3: {
                id: 3,
                first_name: "David",
                last_name: "Hope",
                email: "davidh@mail.com",
                review_id: 2
            },
            4: {
                id: 4,
                first_name: "Lena",
                last_name: "Smith",
                email: "lenas@mail.com",
                business_id: 2
            }
        },
        businesses: {
            1: {
                id: 1,
                owner_id: 1,
                name: "Food",
                category: "Korean",
                address: "123 45TH AVE",
                city: "New York",
                state: "NY",
                zip_code: 10001,
                phone_number: 1234567890,
                website: "www.food.com",
                review_id: 1
            },
            2: {
                id: 2,
                owner_id: 4,
                name: "Sushi Time",
                category: "Japanese",
                address: "67 90TH ST",
                city: "New York",
                state: "NY",
                zip_code: 10001,
                phone_number: 9876543210,
                website: "www.sushit.com",
                review_id: 2
            }
        },
        reviews: {
            1: {
                id: 1,
                author_id: 2,
                business_id: 1,
                body: "Everything tastes so good!",
                rating: 5
            },
            2: {
                id: 2,
                author_id: 3,
                business_id: 1,
                body: "It was okay.",
                rating: 4
            },
            3: {
                id: 3,
                author_id: 2,
                business_id: 2,
                body: "Not too fresh.",
                rating: 3
            }
        },
        ui: {
            loading: true / false
        },
        errors: {
            login: ["Incorrect username/password"]
        },
        session: { 
            currentUserId: 1 
        }
    }
}
```