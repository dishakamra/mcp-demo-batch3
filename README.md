# mcp-demo-batch3

## Setup

1. Clone the repository
2. Install dependencies: `npm install`
3. Configure environment variables in `.env`

## Run Commands

```bash
npm start          # Start the application
npm run dev        # Development mode with hot reload
npm test           # Run tests
npm run build      # Build for production
```

## Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/health` | Health check |
| POST | `/api/data` | Create new data |
| GET | `/api/data/:id` | Get data by ID |
| PUT | `/api/data/:id` | Update data |
| DELETE | `/api/data/:id` | Delete data |

## Testing

Run the test suite:

```bash
npm test           # Run all tests
npm run test:watch # Run tests in watch mode
npm run test:coverage # Generate coverage report
```

Tests are located in the `__tests__` directory and use Jest as the testing framework.
