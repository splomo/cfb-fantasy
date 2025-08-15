# CFB Fantasy

A polyglot application for college football fantasy sports, built with modern development practices.

## Architecture

This repository contains multiple services:

- **Frontend**: React application with TypeScript
- **Backend**: Python API service with FastAPI

## Project Structure

```
cfb-fantasy/
├── frontend/              # React TypeScript application
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── ...
├── backend/               # Python FastAPI service
│   ├── app/
│   ├── tests/
│   ├── requirements.txt
│   └── ...
├── docker-compose.yml     # Multi-service orchestration
├── .github/               # CI/CD workflows
└── README.md
```

## Getting Started

### Prerequisites

- Node.js 18+ and npm/yarn
- Python 3.11+
- Docker and Docker Compose (optional)

### Development Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd cfb-fantasy
   ```

2. **Set up the frontend**
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

3. **Set up the backend**
   ```bash
   cd backend
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   pip install -r requirements.txt
   uvicorn app.main:app --reload
   ```

4. **Using Docker (Alternative)**
   ```bash
   docker-compose up --build
   ```

## Development Workflow

### Frontend Development
- **Start dev server**: `npm run dev`
- **Run tests**: `npm test`
- **Build**: `npm run build`
- **Lint**: `npm run lint`

### Backend Development
- **Start server**: `uvicorn app.main:app --reload`
- **Run tests**: `pytest`
- **Format code**: `black .`
- **Lint**: `flake8`

## Testing

Each service has its own test suite:
- Frontend: Jest and React Testing Library
- Backend: pytest with async support

Run all tests: `./scripts/test-all.sh`

## Deployment

The application uses GitHub Actions for CI/CD:
- **Pull Requests**: Run tests and linting
- **Main Branch**: Deploy to staging/production

## Contributing

1. Create a feature branch
2. Make your changes
3. Run tests locally
4. Submit a pull request

## License

[License information]
