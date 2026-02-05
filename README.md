# Express PostgreSQL Insert API 🚀

A beginner-friendly **Express.js REST API** that demonstrates how to insert data into a **PostgreSQL database** using request body parsing and input validation with `express-validator`.

This project focuses on **POST APIs**, **body validation**, and **secure database operations**.

---

## 📂 Project Structure
```js
Express-postgresql-insert-api
│
├── db.js # PostgreSQL connection pool
├── insert.js # Express server & API routes
├── package.json
└── README.md
```
## ⚙️ Configure the PostgreSQL connection pool (`db.js`)
```js
const { Pool } = require('pg');
const pool = new Pool({
   user: 'your_username',
   host: 'localhost',
   database: 'your_database_name',
   password: 'YOUR_PASSWORD',
   port: 5432,                     // Default PostgreSQL port

  });
  
  module.exports = pool;
```
## Create Your Express Server
Create a file: insert.js
```js
// insert.js
const express = require('express');
const { body, validationResult } = require('express-validator');
const pool = require('./db');
const bodyParser = require('body-parser');
const app = express();
const PORT = 2000;

app.use((req, res, next) => {
  res.setHeader('Access-Control-Allow-Origin', '*'); // Or specify your origin
  res.setHeader('Access-Control-Allow-Methods', 'GET, POST, OPTIONS, PUT, DELETE');
  res.setHeader('Access-Control-Allow-Headers', 'Content-Type, Authorization');
  res.setHeader('Access-Control-Allow-Credentials', true); // If needed
  next();
});

// Middleware to parse JSON
app.use(express.json());

// Middleware to parse JSON
app.use(bodyParser.json());

app.get('/',(req, res) => {
    res.send(`<h1>EXPRESS JS API</h1>`);
});
//---------------------------------with bodyParser--------------------------------------
// Define a route to query the database
app.post('/addemploye', async (req, res) => {
    try {
      const {mobile,name} = req.body;   
      //Get 'menu_name,menu_price,gid,qid' from route parameters
      const result = await pool.query('INSERT INTO employe (mobile,name) VALUES ($1, $2) RETURNING *',[mobile,name]);
      //res.json(result.rows);
      res.json('{status: "200", message: "Save success"}')
          } catch (err) {
      console.error('Error executing query', err.stack);
      res.status(500).send('Internal Server Error');
    }
  });
  //------------------------------with validation-----------------------------
// Define a route to query the database
app.post('/addemployeById', [ 
  body('mobile').notEmpty().withMessage('mobile is required'),
  body('name').notEmpty().withMessage('name is required'),
  
],async (req, res) => {
  try {
      const errors = validationResult(req);
   if (!errors.isEmpty()) {
  return res.status(400).json({ errors: errors.array() });
   }else{
    const { mobile,name } = req.body;   
    //Get 'name,mobile' from route parameters
    const result = await pool.query('INSERT INTO employe (mobile,name) VALUES ($1, $2) RETURNING *',[mobile,name]);
    //res.json(result.rows);
    res.send('{status: "200", message: "Save success"}')
   }
        } catch (err) {
    console.error('Error executing query', err.stack);
    res.status(500).send('Internal Server Error');
  }
});  
     // Start the server
  app.listen(PORT,() => {
    console.log(`Server running on http://localhost:${PORT}`);
  });  
  
```
## 🚀 API Endpoints
### 🔹 Test API
```js
GET /
```
#### Response:
```js
<h1>EXPRESS JS API</h1>
```
### 🔹 Add Employee (Without Validation)
- POST /addemploye

#### Request Body:
```js
{
  "mobile": "9876543210",
  "name": "Rahul"
}
```
#### Response:
```js
{
  "status": "200",
  "message": "Save success"
}
```
### 🔹 Add Employee (With Validation)
- POST /addemployeById

#### Request Body:
```js
{
  "mobile": "9876543210",
  "name": "Amit"
}
```
### Validation Rules:
- mobile must not be empty
- name must not be empty
- Error Response Example:
```js
{
  "errors": [
    {
      "msg": "mobile is required",
      "param": "mobile",
      "location": "body"
    }
  ]
}  
 ```
## 🎯 Learning Outcomes
- Handling POST requests in Express.js
- Parsing request body using middleware
- Validating input with express-validator
- Secure INSERT queries using PostgreSQL
- Real-world backend API structure
  
## 👨‍💻 Author

- Kumlesh Kurre
- Backend Developer
- Skills: Express.js | Node.js | PostgreSQL | REST APIs
 
## ⭐ Support
If you like this project, please ⭐ star the repository to support my work!
  
