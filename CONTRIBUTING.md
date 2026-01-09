# Contributing to KAITO Chat Interface

Thank you for your interest in contributing! This is a sample repository for demonstration purposes, but we welcome improvements and adaptations.

## Development Setup

### Prerequisites

- Python 3.11+
- Node.js 20+
- Docker and Docker Compose
- Azure CLI (for AKS deployment)
- kubectl (for Kubernetes)

### Local Development

1. Clone the repository:
```bash
git clone https://github.com/erleonard/eps-accelerate-kaito.git
cd eps-accelerate-kaito
```

2. Run the setup script:
```bash
./tools/setup-local.sh
```

3. Start the services:
```bash
docker-compose up
```

Or manually:

**Backend:**
```bash
cd backend
source venv/bin/activate
uvicorn main:app --reload
```

**Frontend:**
```bash
cd frontend
npm run dev
```

## Project Structure

```
eps-accelerate-kaito/
├── backend/                 # FastAPI backend
│   ├── main.py             # Main application entry point
│   ├── config.py           # Configuration management
│   ├── database.py         # Database models and setup
│   ├── schemas.py          # Pydantic schemas
│   ├── kaito_service.py    # KAITO integration
│   ├── requirements.txt    # Python dependencies
│   └── Dockerfile          # Backend container image
├── frontend/               # React frontend
│   ├── src/
│   │   ├── components/     # React components
│   │   ├── styles/         # CSS stylesheets
│   │   ├── api.js          # API client
│   │   ├── App.jsx         # Main app component
│   │   └── main.jsx        # Entry point
│   ├── package.json        # Node.js dependencies
│   ├── vite.config.js      # Vite configuration
│   └── Dockerfile          # Frontend container image
├── k8s/                    # Kubernetes manifests
│   ├── kaito/              # KAITO workspace configs
│   ├── cnpg/               # PostgreSQL cluster configs
│   └── app/                # Application deployments
├── docs/                   # Documentation
│   ├── ARCHITECTURE.md     # Architecture overview
│   └── DEPLOYMENT.md       # Deployment guide
├── tools/                  # Helper scripts
│   ├── mock_model_server.py # Mock server for dev
│   ├── setup-local.sh      # Local setup script
│   └── deploy.sh           # AKS deployment script
├── docker-compose.yml      # Local development stack
├── .gitignore              # Git ignore patterns
└── README.md               # Project documentation
```

## Code Style

### Python (Backend)

- Follow PEP 8
- Use type hints
- Use async/await for I/O operations
- Document functions with docstrings

Format with:
```bash
black .
flake8 .
```

### JavaScript (Frontend)

- Use functional components with hooks
- Follow React best practices
- Use meaningful variable names
- Add comments for complex logic

Lint with:
```bash
npm run lint
```

## Testing

### Backend Tests

```bash
cd backend
pytest
```

### Frontend Tests

```bash
cd frontend
npm test
```

## Making Changes

1. Create a feature branch:
```bash
git checkout -b feature/your-feature-name
```

2. Make your changes and test thoroughly

3. Commit with clear messages:
```bash
git commit -m "Add feature: description"
```

4. Push to your fork:
```bash
git push origin feature/your-feature-name
```

5. Create a Pull Request

## Pull Request Guidelines

- Describe what your PR does
- Include test results if applicable
- Update documentation if needed
- Keep changes focused and minimal
- Ensure CI checks pass

## Reporting Issues

When reporting issues, please include:

- Clear description of the problem
- Steps to reproduce
- Expected vs actual behavior
- Environment details (OS, versions, etc.)
- Relevant logs or screenshots

## Security

If you discover a security vulnerability, please email the maintainers directly instead of opening an issue.

## License

By contributing, you agree that your contributions will be licensed under the same license as the project.

## Questions?

Feel free to open an issue for questions or discussions about potential contributions.
