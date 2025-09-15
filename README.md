# PostgreSQL Docker Project

This project sets up a PostgreSQL database using Docker Compose. It includes a `docker-compose.yml` file for defining the services and a `.env` file for managing environment variables securely.

## Prerequisites

- Docker installed on your machine
- Docker Compose installed

## Project Structure

```
postgres-docker-project
├── docker-compose.yml
├── .env
└── README.md
```

## Setup Instructions

1. Clone this repository or download the project files to your local machine.

2. Navigate to the project directory:

   ```bash
   cd postgres-docker-project
   ```

3. Create a `.env` file with the necessary environment variables. You can use the provided `.env` template as a reference.

4. Start the PostgreSQL service using Docker Compose:

   ```bash
   docker-compose up -d
   ```

5. Access the PostgreSQL database using a PostgreSQL client or through the command line. The database will be available on the port specified in the `docker-compose.yml` file.

## Environment Variables

The following environment variables can be configured in the `.env` file:

- `POSTGRES_DB`: The name of the database to create.
- `POSTGRES_USER`: The username for the database.
- `POSTGRES_PASSWORD`: The password for the database user.

## Stopping the Service

To stop the PostgreSQL service, run:

```bash
docker-compose down
```

## Additional Information

For more details on PostgreSQL configuration and usage, refer to the official PostgreSQL documentation.