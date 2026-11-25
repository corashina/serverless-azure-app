# Azure Serverless Social App

A small social feed built on Azure Functions. Users can register, sign in, post, and follow each other. The React client talks to a set of HTTP-triggered functions that share one MongoDB connection (Azure Cosmos DB's MongoDB API).

## Structure

- `client/`: React app (Create React App, Material UI)
- `server/`: one Azure Function per endpoint (`AuthenticateUser`, `Users`, `UserId`, `Posts`, `PostId`, `UserPosts`, `Follow`), with shared Mongoose schemas in `schema/` and the cached connection in `utils/db.js`

## How to run

1. In `server/`, run `npm install`, set `user`, `dbpassword`, `host`, `port` and `dbname` in `local.settings.json`, and start the functions with `func start`
2. In `client/`, run `npm install` and `npm start`
