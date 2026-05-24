# OctoFit Tracker Backend

Node.js + Express + TypeScript backend for the OctoFit Tracker application.

## Configuration

- **Port**: 8000
- **Database**: MongoDB on port 27017
- **Database Name**: octofit

## Installation

```bash
npm install
```

## Development

```bash
npm run dev
```

The server will start at `http://localhost:8000`

## Build

```bash
npm run build
```

## Production

```bash
npm run start
```

## Project Structure

- `src/` - TypeScript source files
- `dist/` - Compiled JavaScript output
- `tsconfig.json` - TypeScript configuration

## Dependencies

- **express**: Web framework
- **mongoose**: MongoDB object modeling
- **typescript**: TypeScript compiler
- **ts-node**: TypeScript execution for Node.js
