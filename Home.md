# Welcome to the ConsumeLess-backend wiki!

## API Routes

| Method | Route | Info | Token Required? |
| ---| --- | --- | ---|
| GET | [/](#/) | redirects to api/item/index | X |
| POST | [/login](#/login) | creates an auth token | X |
| GET | [api/items](#/api/items) | All user's items | Y |
| GET | api/item/index | All items regardless of user | X |
| GET | api/item/item_id | Specific item | X |
| POST | api/item/new | Create new item | Y |
| GET | api/categories/category_name | Return all items in specified category | X |
| GET | api/user/user_id | Specific user | X |
| POST | api/user/new | Create new user (registration) and auth token | X |
| GET | api/bookings | All of the items with bookings user has requested | Y |
| GET | api/booking/requests | All items with booking requests for user's items | Y |
| GET | api/booking/confirmed | All items with bookings user has confirmed | Y |
| POST | api/booking/new | Create new booking request | Y |
| PATCH | api/booking/booking_id | Confirms booking | Y |
| DELETE | api/booking/booking_id | Rejects booking by deleting it | Y |

#/login

| Inputs | Outputs |
| --- | --- |
| username, password | error(400, "User does not exist"), error(400, "Invalid password"), "successfully logged in user: {user.username}" |

#api/item

| Inputs | Outputs |
| --- | --- |
| username, password | error(400, "User does not exist"), error(400, "Invalid password"), "successfully logged in user: {user.username}" |



