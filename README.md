# PrepSphere

PrepSphere is an AI-powered technical interview practice app. Pick a topic, answer spoken interview questions, and get instant feedback with a score and an ideal answer powered by Gemini.

Live app: https://prepsphere-frontend.vercel.app/

## Features

- Topic-based technical interview practice
- AI-generated interview questions
- Voice-based answer recording with browser speech recognition
- AI evaluation with score, feedback, and model answer
- Final results page with question-by-question breakdown
- Separate React frontend and Express backend deployments

## Tech Stack

**Frontend**
- React
- Vite
- Tailwind CSS
- React Router
- Axios

**Backend**
- Node.js
- Express
- Gemini API
- CORS
- dotenv

**Deployment**
- Frontend: Vercel
- Backend: Vercel serverless function

## Project Structure

```text
PrepSphere
├── backend
│   ├── index.js
│   ├── package.json
│   ├── vercel.json
│   └── .env.example
└── frontend
    ├── index.html
    ├── package.json
    ├── vite.config.js
    └── src
        ├── App.jsx
        ├── config.js
        └── pages
```

## Local Setup

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/PrepSphere.git
cd PrepSphere
```

Install backend dependencies:

```bash
cd backend
npm install
```

Create a backend `.env` file:

```bash
cp .env.example .env
```

Add your Gemini API key:

```env
GEMINI_API_KEY=your_gemini_api_key_here
GEMINI_MODEL=gemini-2.0-flash,gemini-2.5-flash-lite,gemini-2.5-flash
```

Start the backend:

```bash
npm start
```

The backend runs on:

```text
http://localhost:5000
```

Install frontend dependencies:

```bash
cd ../frontend
npm install
```

Start the frontend:

```bash
npm run dev
```

The frontend runs on:

```text
http://localhost:5173
```

## Environment Variables

### Backend

| Variable | Required | Description |
| --- | --- | --- |
| `GEMINI_API_KEY` | Yes | Gemini API key used by the backend |
| `GEMINI_MODEL` | No | Comma-separated fallback model list |

### Frontend

| Variable | Required | Description |
| --- | --- | --- |
| `VITE_API_BASE_URL` | No for local, yes for production | Backend API base URL |

For local development, the frontend defaults to:

```text
http://localhost:5000
```

For production, set:

```env
VITE_API_BASE_URL=https://your-backend-url.vercel.app
```

## Deployment

This project is deployed as two Vercel projects from the same repository.

### Backend Deployment

Create a Vercel project with:

```text
Root Directory: backend
Framework Preset: Express
Build Command: None
Output Directory: N/A
Install Command: npm install
```

Add environment variables:

```env
GEMINI_API_KEY=your_gemini_api_key_here
GEMINI_MODEL=gemini-2.0-flash,gemini-2.5-flash-lite,gemini-2.5-flash
```

### Frontend Deployment

Create a second Vercel project with:

```text
Root Directory: frontend
Framework Preset: Vite
Build Command: npm run build
Output Directory: dist
Install Command: npm install
```

Add environment variable:

```env
VITE_API_BASE_URL=https://your-backend-url.vercel.app
```

After frontend deployment, add the frontend URL to the backend CORS origin list in `backend/index.js`.

## Scripts

Backend:

```bash
npm start
npm run dev
```

Frontend:

```bash
npm run dev
npm run build
npm run lint
npm run preview
```

## Testing Checklist

- Open the frontend URL
- Select a topic
- Confirm that a question loads
- Allow microphone permission
- Record an answer
- Submit the answer
- Confirm feedback, score, and ideal answer appear
- Complete all questions and check the results page

## Security Notes

- Never commit `.env` files.
- Keep `GEMINI_API_KEY` only in local `.env` files and Vercel environment variables.
- Rotate the API key if it is ever exposed.

## License

This project is for educational and portfolio use.
