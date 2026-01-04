# Private Interactive Itinerary App

A modern web application for couples to collaboratively plan dates and events with real-time synchronization, calendar integration, file attachments, and notification reminders.

## Features

- 📅 **Calendar View** - Monthly calendar with event visualization
- 👥 **Real-time Collaboration** - WebSocket-based synchronization between partners
- 📎 **File Attachments** - Upload and manage photos and documents
- 🔔 **Notifications** - Browser notifications and in-app notification center
- 💾 **Hybrid Storage** - Local storage with optional cloud sync
- 🔒 **Private & Secure** - JWT authentication and encrypted data

## Tech Stack

### Frontend
- React with TypeScript
- Vite
- Tailwind CSS
- Socket.io-client
- Zustand (state management)
- React Calendar
- date-fns

### Backend
- Node.js with Express
- TypeScript
- Socket.io
- SQLite (better-sqlite3)
- JWT authentication
- Multer (file uploads)

## Setup Instructions

### Prerequisites
- Node.js (v18 or higher)
- npm or yarn

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file (copy from `.env.example`):
```bash
cp .env.example .env
```

4. Update `.env` with your configuration:
```
PORT=5000
JWT_SECRET=your-secret-key-change-in-production
JWT_REFRESH_SECRET=your-refresh-secret-key-change-in-production
DATABASE_PATH=./data/itinerary.db
UPLOAD_DIR=./uploads
MAX_FILE_SIZE=10485760
NODE_ENV=development
```

5. Start the development server:
```bash
npm run dev
```

The backend will run on `http://localhost:5000`

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

The frontend will run on `http://localhost:3000`

## Usage

1. **Register/Login**: Create an account or login with existing credentials
2. **Link Partner**: Connect with your partner by entering their email
3. **Create Events**: Click on any date in the calendar to create a new event
4. **Edit Events**: Click on an event to edit or delete it
5. **Add Attachments**: Upload photos or documents to events
6. **Set Reminders**: Add reminders to get notified before events
7. **Real-time Sync**: Changes are automatically synchronized between partners

## Project Structure

```
itinerary-app/
├── frontend/          # React frontend application
│   ├── src/
│   │   ├── components/    # React components
│   │   ├── hooks/         # Custom React hooks
│   │   ├── services/      # API and service layers
│   │   ├── store/         # Zustand state management
│   │   └── types/         # TypeScript type definitions
│   └── package.json
├── backend/           # Node.js backend server
│   ├── src/
│   │   ├── routes/        # API routes
│   │   ├── middleware/    # Express middleware
│   │   ├── socket/        # Socket.io handlers
│   │   ├── database/      # Database setup
│   │   └── server.ts      # Main server file
│   └── package.json
├── shared/            # Shared TypeScript types
└── README.md
```

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/link-partner` - Link partner account
- `POST /api/auth/refresh` - Refresh access token

### Events
- `GET /api/events` - Get all events
- `GET /api/events/:id` - Get single event
- `POST /api/events` - Create event
- `PUT /api/events/:id` - Update event
- `DELETE /api/events/:id` - Delete event

### Files
- `POST /api/files/upload/:eventId` - Upload file
- `GET /api/files/:id` - Get file
- `DELETE /api/files/:id` - Delete file

## Security Features

- JWT-based authentication
- Password hashing with bcrypt
- File upload validation
- CORS configuration
- Input validation and sanitization

## Development

### Building for Production

**Frontend:**
```bash
cd frontend
npm run build
```

**Backend:**
```bash
cd backend
npm run build
npm start
```

## Deployment

For detailed deployment instructions, see [DEPLOYMENT.md](./DEPLOYMENT.md).

### Quick Deploy Options

**Backend:**
- **Railway**: `railway up` (from backend directory)
- **Render**: Connect GitHub repo, set build/start commands
- **Heroku**: `heroku create && git push heroku main`

**Frontend:**
- **Vercel**: `vercel` (from frontend directory)
- **Netlify**: `netlify deploy --prod`
- **Cloudflare Pages**: Connect repo via dashboard

### Environment Variables

**Backend (.env):**
```env
PORT=5000
NODE_ENV=production
JWT_SECRET=your-secure-secret
JWT_REFRESH_SECRET=your-secure-refresh-secret
DATABASE_PATH=./data/itinerary.db
UPLOAD_DIR=./uploads
FRONTEND_URL=https://your-frontend-domain.com
```

**Frontend (.env.production):**
```env
VITE_API_URL=https://your-backend-domain.com/api
VITE_SOCKET_URL=https://your-backend-domain.com
```

## License

MIT

