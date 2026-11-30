# Book Store (MERN)

A small full-stack CRUD app for managing a book catalog: add books with a title, author, price and cover image, then edit or delete them from the home page.

![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Chakra UI](https://img.shields.io/badge/Chakra_UI-319795?logo=chakraui&logoColor=white)

## What it covers

- REST API in Express with a Mongoose `Book` model
- React frontend with Chakra UI and React Router
- Client state in a Zustand store that calls the API and keeps the list in sync after each change
- Form validation on the client before any request is sent

## API

| Method | Route | Action |
|---|---|---|
| `GET` | `/api/book` | List books |
| `POST` | `/api/book` | Add a book |
| `PUT` | `/api/book/:id` | Update a book |
| `DELETE` | `/api/book/:id` | Delete a book |

## Run it locally

Create a `.env` in the project root:

```
MONGO_STRING=...
SERVER_PORT=5000
```

```bash
npm install && npm install --prefix frontend
npm run dev                      # API with nodemon
npm run dev --prefix frontend    # React app (Vite)
```

---

An early learning project from March 2025. For my current work, see [AbotSari](https://github.com/Zagreeed/AbotSari-ShowCase).
Built by **Danley Galan** · [LinkedIn](https://www.linkedin.com/in/danley-galan-abb26b392/) · [GitHub](https://github.com/Zagreeed)
