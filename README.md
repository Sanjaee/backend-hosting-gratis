# TODO List Backend API

Express.js backend dengan Prisma untuk aplikasi TODO List.

## Setup

1. Install dependencies:
```bash
npm install
```

2. Setup PostgreSQL database dan buat file `.env` di root directory dengan isi:
```
DATABASE_URL="postgresql://username:password@localhost:5432/todolist?schema=public"
PORT=3000
```

**Contoh untuk PostgreSQL:**
- Local: `postgresql://postgres:password@localhost:5432/todolist?schema=public`
- Supabase: `postgresql://postgres:[YOUR-PASSWORD]@[YOUR-PROJECT-REF].supabase.co:5432/postgres`
- Railway/Heroku: Gunakan connection string yang disediakan platform

**Setup PostgreSQL (jika belum ada):**
- Install PostgreSQL: https://www.postgresql.org/download/
- Buat database: `CREATE DATABASE todolist;`
- Atau gunakan cloud database seperti Supabase, Railway, atau Neon

3. Generate Prisma Client:
```bash
npm run prisma:generate
```

4. Jalankan migration database:
```bash
npm run prisma:migrate
```

5. Start server:
```bash
npm start
```

atau untuk development dengan auto-reload:
```bash
npm run dev
```

## API Endpoints

### Users

- `GET /api/users` - Get all users
- `GET /api/users/:id` - Get user by ID
- `POST /api/users` - Create new user
  ```json
  {
    "email": "user@example.com",
    "name": "John Doe"
  }
  ```
- `PUT /api/users/:id` - Update user
- `DELETE /api/users/:id` - Delete user

### Todos

- `GET /api/todos/user/:userId` - Get all todos for a user
- `GET /api/todos/:id` - Get todo by ID
- `POST /api/todos` - Create new todo
  ```json
  {
    "title": "My Todo",
    "description": "Todo description",
    "userId": "user-uuid"
  }
  ```
- `PUT /api/todos/:id` - Update todo
  ```json
  {
    "title": "Updated Todo",
    "description": "Updated description",
    "completed": true
  }
  ```
- `DELETE /api/todos/:id` - Delete todo

## Database Schema

### User
- id (UUID)
- email (String, unique)
- name (String)
- createdAt (DateTime)
- updatedAt (DateTime)

### TodoList
- id (UUID)
- title (String)
- description (String, optional)
- completed (Boolean, default: false)
- userId (String, foreign key)
- createdAt (DateTime)
- updatedAt (DateTime)
