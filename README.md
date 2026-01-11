# Superheroes API

A Flask API for tracking heroes and their superpowers.

## Description

This API allows users to manage heroes, their powers, and the relationships between them. It provides endpoints to retrieve, create, and update heroes and powers, as well as assign powers to heroes with strength levels.

## Features

- Retrieve all heroes and their basic information
- Get detailed information about a specific hero including their powers
- Retrieve all powers
- Get details of a specific power
- Update power descriptions
- Create hero-power associations with strength levels

## Setup Instructions

1. Clone the repository:
   ```
   git clone <repository-url>
   cd superheroes
   ```

2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

3. Set up the database:
   ```
   flask db upgrade
   ```

4. Seed the database with sample data:
   ```
   python3 seed.py
   ```

5. Run the application:
   ```
   python3 app.py
   ```

The API will be available at `http://localhost:5555`.

## API Endpoints

### GET /heroes
Returns a list of all heroes.

**Response:**
```json
[
  {
    "id": 1,
    "name": "Kamala Khan",
    "super_name": "Ms. Marvel"
  }
]
```

### GET /heroes/:id
Returns details of a specific hero including their powers.

**Response:**
```json
{
  "id": 1,
  "name": "Kamala Khan",
  "super_name": "Ms. Marvel",
  "hero_powers": [
    {
      "id": 1,
      "hero_id": 1,
      "power_id": 2,
      "strength": "Strong",
      "power": {
        "description": "gives the wielder the ability to fly through the skies at supersonic speed",
        "id": 2,
        "name": "flight"
      }
    }
  ]
}
```

### GET /powers
Returns a list of all powers.

**Response:**
```json
[
  {
    "description": "gives the wielder super-human strengths",
    "id": 1,
    "name": "super strength"
  }
]
```

### GET /powers/:id
Returns details of a specific power.

**Response:**
```json
{
  "description": "gives the wielder super-human strengths",
  "id": 1,
  "name": "super strength"
}
```

### PATCH /powers/:id
Updates the description of a power.

**Request Body:**
```json
{
  "description": "Updated description with at least 20 characters"
}
```

**Response:**
```json
{
  "description": "Updated description with at least 20 characters",
  "id": 1,
  "name": "super strength"
}
```

### POST /hero_powers
Creates a new hero-power association.

**Request Body:**
```json
{
  "strength": "Average",
  "power_id": 1,
  "hero_id": 3
}
```

**Response:**
```json
{
  "id": 11,
  "hero_id": 3,
  "power_id": 1,
  "strength": "Average",
  "hero": {
    "id": 3,
    "name": "Gwen Stacy",
    "super_name": "Spider-Gwen"
  },
  "power": {
    "description": "gives the wielder super-human strengths",
    "id": 1,
    "name": "super strength"
  }
}
```

## Models

### Hero
- id: Integer (Primary Key)
- name: String
- super_name: String

### Power
- id: Integer (Primary Key)
- name: String
- description: String (must be at least 20 characters)

### HeroPower
- id: Integer (Primary Key)
- strength: String (must be 'Strong', 'Weak', or 'Average')
- hero_id: Integer (Foreign Key to Hero)
- power_id: Integer (Foreign Key to Power)

## Validations

- Power descriptions must be present and at least 20 characters long
- HeroPower strength must be one of: 'Strong', 'Weak', 'Average'

## Error Handling

- 404: Resource not found
- 400: Validation errors

## Technologies Used

- Flask
- SQLAlchemy
- Flask-Migrate
- SQLite

## License

This project is licensed under the MIT License.