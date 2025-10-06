# ALU_CRUD_API

A simple CRUD API for managing moto bookings.

## Running with Docker

### Build the Docker image

```bash
docker build -t moto-booking-api .
```

### Run the Docker container

```bash
docker run -p 8000:8000 -d --name moto-api moto-booking-api
```

This will start the API server on port 8000. You can access it at http://localhost:8000.

### View logs

```bash
docker logs moto-api
```

### Stop the container

```bash
docker stop moto-api
```

### Remove the container

```bash
docker rm moto-api
```

## API Endpoints

- GET `/` - Get all bookings
- GET `/?id=<id>` - Get booking by ID
- POST `/` - Create a new booking