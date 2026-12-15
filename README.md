<h1 align="center">LookUp</h1>

<p align="center">
  <b>A classifieds marketplace with live chat between buyer and seller.</b><br>
  Post an item, search by category, message the seller and get notified in real time.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black" alt="React 18">
  <img src="https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white" alt="Node.js and Express">
  <img src="https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white" alt="MongoDB">
  <img src="https://img.shields.io/badge/Socket.IO-real%20time-010101?logo=socketdotio&logoColor=white" alt="Socket.IO">
  <img src="https://img.shields.io/badge/year-2022-lightgrey" alt="2022">
</p>

---

## Features

- **Listings** with photos, price, condition, category and place. Edit them, mark them as sold or remove them.
- **17 categories, most with subcategories**, keyword search, and lists that load more as you go.
- **Chat for each listing.** A buyer and a seller have a separate conversation about every item, and
  messages arrive without reloading the page.
- **Live notifications**, marked as read or cleared from the header.
- **Profiles** with a seller's active and sold items, and your own saved listings.
- **Sign-in** with hashed passwords and JWT access and refresh tokens.

## How it fits together

```mermaid
flowchart LR
  C[React client<br>Redux] -- REST /api --> S[Express server]
  C <-- Socket.IO<br>messages, notifications --> S
  S --> M[(MongoDB)]
  C -- photos --> CL[Cloudinary]
```

Every message is saved through the REST API and also sent over Socket.IO to the other person if they are
online, so nothing is lost when they are not.

## Tech stack

| Part | Tools |
|---|---|
| Client | React 18, React Router 5, Redux with redux-thunk, React Bootstrap, axios |
| Server | Node.js, Express, Socket.IO, Mongoose, bcrypt, jsonwebtoken |
| Services | MongoDB, Cloudinary for photos |

## Getting started

You need Node.js and a MongoDB database.

**1. Server.** Put your own values into `LookUp/server/.env`:

```env
MONGODB_URL=mongodb://localhost:27017/lookup
ACCESS_TOKEN_SECRET=a-long-random-string
REFRESH_TOKEN_SECRET=another-long-random-string
```

```bash
cd LookUp/server
npm install
npm start            # http://localhost:5000
```

**2. Client**, in a second terminal:

```bash
cd LookUp/client
npm install
npm start            # http://localhost:3000
```

Photos are uploaded to Cloudinary; set your own account in `client/src/utils/imageUpload.js`.

## Project structure

```
LookUp/client/src/pages/        home, listing, category, search, messages, profile
LookUp/client/src/components/   cards, header, chat, notifications
LookUp/client/src/redux/        actions and reducers
LookUp/server/controllers/      accounts, listings, messages, notifications
LookUp/server/models/           user, listing, conversation, message, notification
LookUp/server/socket/           real-time events
```

## Status

A finished learning project from 2022. This is the complete version; the first one is in
[LookUp](https://github.com/mprtenjaca/LookUp).
