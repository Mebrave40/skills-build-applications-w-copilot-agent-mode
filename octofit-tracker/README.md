# OctoFit Tracker - Multi-Tier Application

A modern multi-tier fitness tracking application built with React 19 (Vite) and Node.js + Express (TypeScript).

## Architecture

### Frontend (React 19 + Vite)
- **Location**: `./frontend`
- **Port**: 5173
- **Build Tool**: Vite
- **Language**: JavaScript/JSX

### Backend (Node.js + Express + TypeScript)
- **Location**: `./backend`
- **Port**: 8000
- **Framework**: Express
- **Language**: TypeScript
- **Database**: MongoDB on port 27017

## Quick Start

### Prerequisites
- Node.js (v18+)
- npm
- MongoDB (running on localhost:27017)

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Visit `http://localhost:5173`

### Backend Setup

```bash
cd backend
npm install
npm run dev
```

Server runs at `http://localhost:8000`

## Project Structure

```
octofit-tracker/
├── frontend/          # React 19 + Vite application
│   ├── src/          # Source code
│   ├── public/       # Static assets
│   └── package.json  # Frontend dependencies
├── backend/          # Express + TypeScript server
│   ├── src/          # TypeScript source
│   ├── dist/         # Compiled JavaScript
│   └── package.json  # Backend dependencies
└── README.md         # This file
```

## Database

MongoDB connection URI: `mongodb://localhost:27017/octofit`

## Development Commands

### Frontend
- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build

### Backend
- `npm run dev` - Start development server with ts-node
- `npm run build` - Compile TypeScript to JavaScript
- `npm run start` - Run compiled JavaScript

## Features (In Development)

- User fitness tracking
- Workout logging
- Progress monitoring
- REST API backend
- MongoDB data persistence

## Technologies

### Frontend
- React 19
- Vite
- ES Modules

### Backend
- Express.js
- TypeScript
- Mongoose (MongoDB ODM)
- Node.js

## License

ISC
