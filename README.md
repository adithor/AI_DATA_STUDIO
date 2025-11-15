# AI Data Studio

AI Data Studio is an AI-driven data management and visualization tool inspired by Azure Data Studio. It enables users to connect to multiple databases, execute queries, and leverage AI for insights, query optimization, and natural language to SQL conversion.

## Features
- Multi-database connectivity (PostgreSQL, MySQL, SQL Server, SQLite).
- SQL editor with syntax highlighting and auto-completion.
- AI-powered natural language to SQL conversion.
- Query optimization and performance recommendations.
- Data visualization and dashboard creation.
- Secure credential storage and query sandboxing.
- Desktop application packaging for Windows, Mac, and Linux.

## Project Structure
- `backend/`: Contains the FastAPI backend.
  - `api/`: API endpoints.
  - `models/`: Database models.
  - `services/`: Business logic and services.
  - `tests/`: Unit and integration tests.
- `frontend/`: Contains the React + Tailwind frontend.
  - `components/`: Reusable UI components.
  - `pages/`: Page-level components.
  - `styles/`: Global and component-specific styles.
- `docker/`: Docker configuration files.
- `docs/`: Project documentation.
- `.github/`: GitHub workflows for CI/CD.

## Getting Started
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/ai-data-studio.git
   ```
2. Navigate to the project directory:
   ```bash
   cd ai-data-studio
   ```
3. Follow the setup instructions in the `docs/` folder.

## License
This project is licensed under the MIT License. See the `LICENSE` file for details.