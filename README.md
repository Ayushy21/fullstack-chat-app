# ✨ Full Stack Realtime Chat App ✨

## Attribution

This project follows [Burak's full-stack chat app tutorial](https://github.com/burakorkmez/fullstack-chat-app) ([video](https://youtu.be/ntKkVrQqBYY)). The original MIT license and copyright notice are preserved in [LICENSE](LICENSE).

Highlights:

- 🌟 Tech stack: MERN + Socket.io + TailwindCSS + Daisy UI
- 🎃 Authentication && Authorization with JWT
- 👾 Real-time messaging with Socket.io
- 🚀 Online user status
- 👌 Global state management with Zustand
- 🐞 Error handling both on the server and on the client

## Local development

Create `backend/.env` with your development credentials. Do not commit the file.

```dotenv
MONGODB_URI=...
PORT=5001
JWT_SECRET=...

CLOUDINARY_CLOUD_NAME=...
CLOUDINARY_API_KEY=...
CLOUDINARY_API_SECRET=...

NODE_ENV=development
```

Install dependencies from the repository root:

```shell
npm install --prefix backend
npm install --prefix frontend
```

Run the backend and frontend in separate terminals from the repository root:

```shell
npm run dev --prefix backend
```

```shell
npm run dev --prefix frontend
```

Open the Vite frontend at `http://localhost:5173`. The backend listens on port 5001 when configured above. For image uploads, configure the Cloudinary credentials.

## Production build (local smoke check)

Set `NODE_ENV=production` in `backend/.env`, then run from the repository root:

```shell
npm run build
npm start
```

Open `http://localhost:5001`. The backend serves the built frontend in production mode.
