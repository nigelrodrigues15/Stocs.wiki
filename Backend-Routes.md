# Backend Routes

## HTML
GET / StaticPagesController#root
## API Endpoints
### users
* GET /api/users - returns the user information of watched stocks and for the stock Search feature
* POST /api/users - sign up
### session
* POST /api/session - log in
* DELETE /api/session - log out
### portfolio
* GET /api/portfolio- returns relevant portfolio(filtered by data/params)
* GET /api/portfolio/:id - returns portfolio
* POST /api/portfolio- creates a portfolio
* PATCH /api/portfolio/:id - edit a portfolio
* DELETE /api/portfolio/:id - remove a portfolio
