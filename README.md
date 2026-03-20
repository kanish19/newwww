# JWT Auth API

Node.js + Express REST API with JWT authentication.

## Environment Variables

Create a \`.env\` file in the root directory and add the following variables as shown in \`.env.example\`:

- \`PORT\`
- \`MONGO_URI\`
- \`JWT_SECRET\`

## Setup

1. Install dependencies: \`npm install\`
2. Start server: \`npm start\` or \`npm run dev\`

## API Endpoints

### Auth
- \`POST /auth/register\` - Register a new user
- \`POST /auth/login\` - Login user and get JWT
- \`GET /auth/profile\` - Get logged-in user info (Requires \`Authorization: Bearer <token>\`)

### Tasks
- \`GET /tasks\` - Get tasks for logged-in user (Requires \`Authorization: Bearer <token>\`)
