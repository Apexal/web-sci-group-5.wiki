1. Create folder `/server/routes/api/<resource>`, where `<resource>` is plural; e.g. `courses`, `users`, etc.
2. Create an `index.js` file in the new folder, this will hold the routes and controllers (example)
3. If the resource corresponds to a database collection, add a `<resource>.model.js` file in the new folder, this will hold the Mongoose schema for the resource (example)
4. Edit `/server/routes/api/index.js` and add the line `router.use('/<resource>', require('./<resource>'));`

Now the API routes you created can be reached at `/api/<resource>/`!