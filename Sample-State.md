```
{
    entities: {
        users: {
            1: {
                id: 1,
                username: 'Gordan Ramsee',
                email: 'bigmuffin@gordanramsee.com',
                reviewIds: [1],
            },
            2: {
                id: 1,
                username: 'Guy Firey',
                email: 'HolyMolyStromboli@myguy.com',
                reviewIds: [2],
            },
            3: {
                id: 1,
                username: 'Emeril Lasagna',
                email: 'BamBamBamBam@gmail.com',
                reviewIds: [3],
            },
            
        }
        business: {
            1: {
                id: 1,
                name: 'Very Fresh Noodles',
                address: '409 W 15th St',
                city: 'New York',
                state: 'NY',
                zipCode: '10011',
                phoneNumber: '(332) 215-6161',
                website: 'http://www.veryfreshnoodles.com',
                cost: '$$',
                open: 11:00AM,
                close: 7:00PM
            },
            2: {
                id: 2,
                name: 'ChongQing Lao Zao',
                address: '37-04 Prince St'
                city: 'Flushing',
                state: 'NY',
                zipCode: '11354',
                phoneNumber: '(917) 563-7171',
                website: 'https://www.chongqinglaozao.com/',
                cost: '$$$',
                open: 12:00PM,
                close: 11:00PM
            },
           
        }
        reviews: {
            1: {
                id: 1,
                reviewText: 'Walked in expecting an sandwich was making my noodles. Better than expected. I cannot feel my tongue too spicy'
                rating: 8,
                userId: [1]
                businessId: [1]
            }
            2: {
                id: 2,
                reviewText: 'There's a long wait. But after you get in it's swell. '
                rating: 1,
                userId: [2]
                businessId: [2]
            }
            3: {
                id: 3,
                reviewText: 'Super popular hot pot restaurant with adorable decor. BAM BAM BAM BAM!'
                rating: 1,
                userId: [3]
                businessId: [2]
            }
        },
        ui: {
            loading: true / false,
        },
        errors: {
            login: ["Woah, try again!"],
                reviewForm: ["Review body cannot be blank"]
        },
        session: { currentUserId: 1 }
    }
}
```