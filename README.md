# jtl-puil-backend

Backend API for the JTL PUIL application, built with Node.js and Express.

## Getting Started

### Prerequisites

- Node.js (v18 or later)
- npm

### Installation

```bash
# Clone the repository
git clone https://github.com/ipulcatur/jtl-puil-backend.git
cd jtl-puil-backend

# Install dependencies
npm install

# Copy example environment file and configure
cp .env.example .env
```

### Running the Server

```bash
# Production
npm start

# Development (with auto-reload)
npm run dev
```

The server runs on `http://localhost:3000` by default.

### API Endpoints

| Method | Path      | Description            |
|--------|-----------|------------------------|
| GET    | `/`       | API status message     |
| GET    | `/health` | Health check endpoint  |

### Running Tests

```bash
npm test
```