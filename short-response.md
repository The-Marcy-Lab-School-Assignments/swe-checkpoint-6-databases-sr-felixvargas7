# Short Response: Databases Checkpoint

Answer each question below in complete sentences. Aim for 3–5 sentences per answer — enough to show that you understand the concept, not just that you memorized a definition. Use the exact terms and concepts from the lessons, but write in your own words. Specific examples and analogies are encouraged.

---

## Question 1

What is the difference between **authentication** and **authorization**? Give a concrete example of how a user would encounter each in the context of a fullstack web application.

**Authentication** refers to the verification of a user within an application, whereas **authorization** checks for what a user has permission to do once authenticated. For example, if a user tries to add an item to a cart in a shoe store website, they would be prompted to login to their account, which is authentication. If a store admin logged into the same shoe store, they would have the ability to change prices of shoes, which a customer logged in wouldn't be able to do. This would be authorization, both users are authenticated, however their permissions on the webpage are different.

## Question 2

Why should passwords **never** be stored as plaintext in a database? Explain what hashing is and its key properties that allow a server to verify a password without ever storing the original?

Passwords should never be stored as plaintext in a database, because attackers who could breach the database would be able to access those passwords. **Hashing** is an answer to this issue; by transforming the password string into a fixed-length string that is computationally impossible to reverse, we are able to prevent attackers from accessing passwords.

The key components of a hashed string derives from the password string created by the user, which alongside **salt**, a random string added to a password before hashing, is hashed to form the new hash string. The two properties of hashing is **one-way**, meaning that the original password produces a completely different hash, and **deterministic**, meaning that the same password always produces the same hash.

Whenever a user registers for an account on a webpage application, the hash string associated with the users password is stored in the database. When logging into that account, the server compares the hash from the entered password to the hash that was created during registration to grant authentication.

## Question 3

Explain what it means when we say that "HTTP is stateless"? Explain why cookies are necessary in order to keep users logged-in across multiple sessions and how a server and a client work together to achieve this functionality.

**Your answer:**
When we say "HTTP is stateless" we mean that when a HTTP protocol request is sent and handled, the server has no memory of the previous request from the client. We use **cookies**, which are small pieces of data set by the server and sent by the browser with each request to that specific domain, to allow for the memory of request for a user by creating a **session**.

When a user logs in to an application, the server creates a session and sends a token in the cookie. Whenever the browser makes a new request, the cookie is automatically sent to the server, which then the server uses to check if the token from the cookies matches to the user.

## Question 4

A frontend can hide a "Delete Account" button from users who aren't logged in. Why isn't that enough to protect the `DELETE /api/users/:id` route on the server? What are the two layers of protection that the backend implements to protect against this?

**Your answer:**
Frontend hiding a "Delete Account" button from users who aren't logged in is not enough to protect the `DELETE /api/users/:id` on the server because anyone can bypass the frontend by sending HTTP request directly using tools such as `curl`, Postman, or even browser DevTools. The two layers of protection that the backend implements against this is **authentication**, which is how the backend verifies a request comes from a logged-in user, and **authorization**, which checks which _specific_ users have permission to perform certain actions on the application.

## Question 5

What is **SQL injection**? Explain what makes the code below unsafe, then describe how parameterized queries fix the problem.

```js
// Unsafe — never do this!
pool.query(`SELECT * FROM users WHERE username = '${username}'`);

// Safe — do this!
pool.query(`SELECT * FROM users WHERE username = $1`, [username]);
```

**SQL injection** is an attack where a malicious user is able to sneak SQL syntax into input. This causes the database to interpret that input as code instead of data, meaning that the database ends up executing commands.

In the code above, we see how the query is using string interpolation. Consequently, the user input is used within that string and the database has no way to distinguish between the query and that user input. This means that a malicious user may input statements that equal true, such as '1' = '1', which is interpreted as true and thus the database sends every row in a users table, along with their sensitive information like passwords, emails, etc.

**Parameterized queries** separate user input from the SQL structure. The database first receives the SQL query string with a placeholder value to compile it, and after that passes the user input as a separate value, which is inserted into the placeholder value after being compiled.

## Question 6

What problem does the **`/api/auth/me`** endpoint pattern solve? When does the frontend call it and what does it return?

`/api/auth/me` allows for persistence across page refreshes.
When using JavaScript's in-memory state, every page refresh wipes any changes made, so the frontend needs a way to verify an existing token without forcing a user login. The frontend calls it on app initialization, checking for a stored token or cookie, sending it to the server, and uses the response to either restore the session or redirect to a login. If it succeeds, the server validates the token and returns the user data, and if it fails it sends a `401` and the frontend treats user as logged out.
