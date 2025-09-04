# Angular .NET Full Stack Application

A full-stack web application built with Angular frontend and .NET Web API backend.

## Project Structure

```
angular-dotnet-app/
├── client/          # Angular application
├── server/          # .NET Web API
├── .github/
│   └── workflows/   # GitHub Actions CI/CD
├── .gitignore
└── README.md
```

## Prerequisites

Before running this application, make sure you have the following installed:

- **Node.js** (version 18 or higher)
- **npm** (comes with Node.js)
- **.NET 8 SDK**
- **Git**

### Verify Prerequisites

```bash
# Check Node.js version
node --version

# Check npm version
npm --version

# Check .NET version
dotnet --version

# Check Git version
git --version
```

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Andreashoj/angular-dotnet-app.git
cd angular-dotnet-app
```

### 2. Setup and Run the Backend (.NET Web API)

```bash
# Navigate to server directory
cd server

# Restore dependencies
dotnet restore

# Run the API (development mode)
dotnet run
```

The API will be available at: `https://localhost:7042` or `http://localhost:5291`

### 3. Setup and Run the Frontend (Angular)

Open a new terminal and:

```bash
# Navigate to client directory
cd client

# Install dependencies
npm install

# Start the development server
ng serve
```

The Angular app will be available at: `http://localhost:4200`

## Development

### Backend Development

The .NET Web API is located in the `server/` directory.

- **Main entry point**: `Program.cs`
- **Controllers**: Controllers will be in `Controllers/` directory
- **Configuration**: `appsettings.json` and `appsettings.Development.json`

#### Common Commands

```bash
cd server

# Build the application
dotnet build

# Run tests
dotnet test

# Publish for production
dotnet publish --configuration Release
```

### Frontend Development

The Angular application is located in the `client/` directory.

- **Main component**: `src/app/app.ts`
- **Routing**: `src/app/app.routes.ts`
- **Styles**: `src/styles.scss`

#### Common Commands

```bash
cd client

# Start development server
ng serve

# Build for production
ng build

# Run tests
ng test

# Run e2e tests
ng e2e

# Generate new component
ng generate component component-name

# Generate new service
ng generate service service-name
```

## API Endpoints

The default .NET Web API template includes:

- **GET** `/weatherforecast` - Returns sample weather data

You can extend this by adding new controllers and endpoints as needed.

## Building for Production

### Backend

```bash
cd server
dotnet publish --configuration Release --output ./publish
```

### Frontend

```bash
cd client
npm run build
```

The built files will be in `client/dist/` directory.

## CI/CD Pipeline

This project includes a GitHub Actions workflow (`.github/workflows/ci-cd.yml`) that:

1. **Tests both frontend and backend** on every push and pull request
2. **Builds and deploys** artifacts when code is pushed to the main branch

The workflow includes:
- .NET build and test
- Angular build and test with headless Chrome
- Artifact uploads for deployment

## Environment Configuration

### Backend

- Development settings: `server/appsettings.Development.json`
- Production settings: `server/appsettings.json`

### Frontend

Angular environment files can be added in `client/src/environments/`:
- `environment.ts` - Development
- `environment.prod.ts` - Production

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Make your changes
4. Commit your changes: `git commit -am 'Add some feature'`
5. Push to the branch: `git push origin feature-name`
6. Submit a pull request

## Technologies Used

### Frontend
- **Angular 18+** - Web framework
- **TypeScript** - Programming language
- **SCSS** - Styling
- **Angular CLI** - Development tools

### Backend
- **.NET 8** - Web framework
- **ASP.NET Core Web API** - API framework
- **C#** - Programming language

### DevOps
- **GitHub Actions** - CI/CD pipeline
- **Git** - Version control

## License

This project is licensed under the MIT License.

## Support

If you encounter any issues or have questions, please create an issue on the GitHub repository.

## Next Steps

Consider adding:
- Database integration (Entity Framework Core)
- Authentication and authorization
- API documentation (Swagger/OpenAPI)
- Docker containerization
- Additional testing (integration tests)
- Error handling and logging
- API rate limiting
- CORS configuration for production
