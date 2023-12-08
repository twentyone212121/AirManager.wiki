# Routes
## /login
POST
params: login, password. \
After authorization set url to user/ or manager/.
### /user User profile loading
POST user/{id}, params: ID (?). \
Return name, passport number, phone number, email, gender, points. + List of current and previous (!!) flights. (flights contain only date, time, number, from-to (well everything without the price....))
### /manager/..../interface Manager page loading (choose action)
POST {create/change/generate}/interface. \
Return corresponding interface for perfoming the operation.
##### /manager/create Manager create flight 
POST create, params: from/to, dep/arr time, number, price, free seats, date. \
Maybe it is better to make from/to correspond to airport rather than city.
##### /manager/search/../interface Manager change existing (choosing how to search)
POST search/by_from_to/interface OR search/by_number/interface.\
Return interface for search by this params.
##### /manager/search/... Manager change existing (after filling search criteria)
POST search/by_from_to params from, to OR search/by_number params number. \
Return list with button change next to each flight.
##### /manager/change Manager change existing (after filling in changes) 
POST change params ?????
##### /manager/generate Manager generate report (choosing what repost) 
POST generate/{passangers/fuel/airport_flights/time_interval_flights}/interface. \
Return corresponding interface.
## /search Search
POST
params: from, to, date. \
Return dep/arr time, from/to, number, duration, price.
## Sort
By JS.
## /buy Buy
POST
params: user_info (...), flight_number (or ID?). \
Now we add this flight to the user list of flights + decrease free seats count (it should be seen to a manager). 
\
\
### pages: 
GET /index, "index.leaf"\
GET /search, "search.leaf"\
GET /login, "sign_in.leaf"\
GET /manager, "manager.leaf" \
GET /user, "profile.leaf"
