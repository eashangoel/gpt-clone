# AI Chat App

A simple AI-powered web app that uses OpenAI's GPT-4o-mini model. Built with Next.js for easy deployment on Vercel.

## Features

- Simple text input interface
- Real-time AI responses from OpenAI
- Works locally and deploys seamlessly to Vercel
- No configuration needed

## Prerequisites

- Node.js (version 14 or higher)
- An OpenAI API key ([Get one here](https://platform.openai.com/api-keys))
- A Vercel account (for deployment)

## Local Setup

### 1. Install Dependencies

```bash
npm install
```

### 2. Set Up Environment Variables

Copy the example environment file and add your OpenAI API key:

```bash
cp .env.example .env.local
```

Then edit `.env.local` and replace `your-api-key-here` with your actual OpenAI API key:

```
OPENAI_API_KEY=sk-your-actual-key-here
```

### 3. Run the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to see the app!

## How to Use

1. Type your question in the text area
2. Click "Submit"
3. Wait for the AI to respond
4. The response will appear below the form

## Deploying to Vercel

### Step 1: Push to GitHub

If you haven't already, create a Git repository and push your code:

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/yourusername/your-repo.git
git push -u origin main
```

### Step 2: Import to Vercel

1. Go to [vercel.com](https://vercel.com) and sign in
2. Click "Add New Project"
3. Import your GitHub repository
4. Vercel will automatically detect that it's a Next.js project

### Step 3: Add Environment Variable

Before deploying, add your OpenAI API key:

1. In the Vercel project settings, go to "Environment Variables"
2. Add a new variable:
   - **Name**: `OPENAI_API_KEY`
   - **Value**: Your OpenAI API key (starts with `sk-`)
3. Click "Save"

### Step 4: Deploy

Click "Deploy" and Vercel will build and deploy your app!

Once deployed, Vercel will give you a URL like `https://your-app.vercel.app`

## Project Structure

```
gpt-clone/
├── pages/
│   ├── index.js          # Main page with UI
│   └── api/
│       └── chat.js       # API route for OpenAI calls
├── package.json          # Dependencies
├── .env.example          # Environment variable template
├── .gitignore           # Git ignore rules
└── README.md            # This file
```

## How It Works

1. **Frontend** (`pages/index.js`): Simple React page with a form
2. **API Route** (`pages/api/chat.js`): Serverless function that calls OpenAI
3. **Flow**: User input → API route → OpenAI → Response displayed

## Troubleshooting

### "OpenAI API key not configured" error

Make sure you've created a `.env.local` file (locally) or added the environment variable in Vercel (for production).

### Module not found errors

Run `npm install` to ensure all dependencies are installed.

### Port 3000 already in use

Either stop the other process using port 3000, or run on a different port:

```bash
PORT=3001 npm run dev
```

## Cost Considerations

This app uses GPT-4o-mini, which is very affordable:
- ~$0.15 per 1M input tokens
- ~$0.60 per 1M output tokens

A typical conversation costs less than $0.01.

## Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [OpenAI API Documentation](https://platform.openai.com/docs)
- [Vercel Deployment Documentation](https://vercel.com/docs)

## License

MIT - Feel free to use this for learning!
