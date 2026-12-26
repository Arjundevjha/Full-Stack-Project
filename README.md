# Full Stack Product Management System

[![License: MITNC-1.1](https://img.shields.io/badge/License-MITNC--1.1-red.svg)](https://github.com/the-shop/mitnc/blob/v1.1/LICENSE)

This repository contains a simple product management application built with a Node.js/Express backend and a React frontend. The backend exposes REST endpoints backed by MongoDB, while the frontend provides CRUD pages for managing products.

## Project Structure

- `backend/` – Express API server and MongoDB models
- `frontend/` – React application created with Create React App

## Requirements

- Node.js (v14 or later)
- npm
- MongoDB (local instance or cloud connection string)

## Setup

Install dependencies for each project:

```bash
npm install            # install root dependencies
cd backend && npm install
cd ../frontend && npm install
```

## Running the Applications

### Backend

The API server listens on **port 4000** by default:

```bash
cd backend
npm start
```

Edit `backend/routes/db.js` to configure the MongoDB connection string.

### Frontend

Run the React dev server on **port 3000**:

```bash
cd frontend
npm start
```

The UI has routes for creating, listing, and editing products.

## License

This project is licensed under the MITNC-1.1 License. See the [LICENSE](LICENSE) file for details.

