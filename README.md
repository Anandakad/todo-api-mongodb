# Todo API

REST API built with Express, MongoDB Atlas and Mongoose.

## Run
1. `npm install`
2. Copy `.env.example` to `.env` and add your MongoDB connection string
3. `npm start`

## Endpoints
| Method | Endpoint | Description | Success |
|---|---|---|---|
| GET | `/todos` | List todos | 200 |
| GET | `/todos/:id` | Get one todo | 200 |
| POST | `/todos` | Create (`{"title":"Study","completed":false}`) | 201 |
| PUT | `/todos/:id` | Update | 200 |
| DELETE | `/todos/:id` | Delete | 204 |

Errors: 400 invalid input or ID, 404 not found, 500 server error.
