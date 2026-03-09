# Short Response Questions

Answer each question below in your own words. Aim for 3–5 sentences per answer. Be specific — use the exact terms and concepts from the lesson.

Your responses will each be evaluated out of 6 points. You can earn 3 points for writing quality and 3 points for the accuracy and precision of the technical content per question.

---

## Question 1: Express vs `node:http`

Express is described as a framework that "wraps" `node:http`. What does that mean? Compare how you would handle a `GET /api/users` request in `node:http` versus in Express. What does Express do for you automatically that you had to write manually with `node:http`?

**Your answer here**:
Express is described as a framework that "wraps" `node:http` because it **simplifies** the logic into more **readable** code. A `GET /api/users` would be handled using **conditional statements** (`if (method === 'GET' && url === '/api/users')`), while Express handles routing through **controllers and endpoints** (`app.get('/api/users', usersCallbackController)`). Express simplifies sending responses with `res.send()`, while in `node:http` a response would be sent back using `.writeHead()`, `res.end()` and `return`.

---

## Question 2: Endpoints, Controllers, and Middleware

What are **controllers** and **middleware** in Express? What are each responsible for and how do they work together to handle incoming requests?

**Your answer here**:
**Controllers** in Express are callback functions that are responsible for handling the **logic of a request and sending a response**. **Middleware** in Express are also callback functions and are **everything in between** the incoming request and the server response. Middleware can be responsible for **logging incoming requests** for the developer or **modifying the request and response objects**. Middleware usually ends its function with `next()` and leads the program to go to the **next controller or middleware**. Both controllers and middleware help **separate concerns** when determining the order in which a server response is processed and sent.

---

## Question 3: Query Strings and Route Parameters

How are **query strings** and **route parameters** similar? How are they different? In your answer, provide an example of when you would use each.

**Your answer here**:
Both query strings and route parameters use the `req` object to access **specific data from the URL of a request**. They are different because **query strings** are typically used to filter or sort through a series of data, such as `/api/quotes?topic=science`. **Route parameters** target a specific piece of data such as an id in a route like `/api/quotes/:id`.

---

## Question 4: Same-Origin Requests

For API fetch calls from a client-side application, explain the difference between fetching from endpoints with relative paths like `/api/quotes` and fetching from endpoints with a full URL like `https://dog.ceo/api/breeds/image/random`. Why do we not send a fetch using a url like `http://localhost:8080/api/quotes`?

**Your answer here**:
The difference between fetching from endpoints with relative paths and endpoints with a full URL, is that **relative paths** allow the request to use the **same origin** as the application and allow for **smooth deployment**. When an application is in development a fetch url with `localhost` will work, but once deployed the application **may not work correctly**. This is because the application would be referencing a specific URL that **only exists within your local machine**. Relative paths allow for the application to run on **any hosting platform**.
