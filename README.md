# HealthHub Backend — Django REST API

A secure and scalable backend system for managing patients, doctors, and their relationships in a healthcare application. Built with Django, Django REST Framework, PostgreSQL, and JWT authentication.

---

## Features

- User registration and JWT-based login  
- Patient management (CRUD, user-specific)  
- Doctor management (CRUD, globally accessible)  
- Patient-doctor mapping (assign, retrieve, remove)  
- Secure endpoints with authentication  
- Environment-based configuration using `.env`  

---

## Tech Stack

| Layer     | Technology                             |
|-----------|-----------------------------------------|
| Backend   | Django, Django REST Framework           |
| Auth      | JWT via `djangorestframework-simplejwt` |
| Database  | PostgreSQL                              |
| Config    | `python-decouple` for env vars          |

---

## Project Structure

```bash
healthhub/
├── core/               # Main app with models, views, serializers
├── healthhub/          # Project settings and URLs
├── manage.py
├── requirements.txt
├── .env.example        # Environment variable template
└── README.md
```

---

## Setup Instructions

### 1. Go to project dir
```bash
cd healthhub
```

### 2. Create a virtual environment
```bash
python -m venv venv
source venv/bin/activate  # Linux / macOS
venv\Scripts\activate     # Windows
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure environment variables  
Create a `.env` file using `.env.example`:

```env
SECRET_KEY=your-secret-key
DB_NAME=your_db_name
DB_USER=your_db_user
DB_PASSWORD=your_db_password
DB_HOST=localhost
DB_PORT=5432
```

### 5. Apply migrations
```bash
python manage.py makemigrations
python manage.py migrate
```

### 6. Run the server
```bash
python manage.py runserver
```

---

## Authentication

- **Register:** `POST /api/auth/register/`  
- **Login:** `POST /api/auth/login/` → returns access & refresh tokens  
- **Refresh:** `POST /api/auth/refresh/`  

Include the JWT token in headers for protected routes:  

```http
Authorization: Bearer <your-access-token>
```

---

## API Endpoints

### Auth
| Method | Endpoint              | Description            |
|--------|-----------------------|------------------------|
| POST   | `/api/auth/register/` | Register new user      |
| POST   | `/api/auth/login/`    | Login and get token    |
| POST   | `/api/auth/refresh/`  | Refresh token          |

### Patients
| Method | Endpoint               | Description                 |
|--------|-------------------------|-----------------------------|
| POST   | `/api/patients/`        | Create patient (auth only) |
| GET    | `/api/patients/`        | List user’s patients       |
| GET    | `/api/patients/<id>/`   | Get patient details        |
| PUT    | `/api/patients/<id>/`   | Update patient             |
| DELETE | `/api/patients/<id>/`   | Delete patient             |

### Doctors
| Method | Endpoint               | Description                  |
|--------|-------------------------|------------------------------|
| POST   | `/api/doctors/`         | Create doctor (auth only)   |
| GET    | `/api/doctors/`         | List all doctors            |
| GET    | `/api/doctors/<id>/`    | Get doctor details          |
| PUT    | `/api/doctors/<id>/`    | Update doctor               |
| DELETE | `/api/doctors/<id>/`    | Delete doctor               |

### Mappings
| Method | Endpoint                                | Description                      |
|--------|------------------------------------------|----------------------------------|
| POST   | `/api/mappings/`                         | Assign doctor to patient         |
| GET    | `/api/mappings/`                         | List all mappings                |
| GET    | `/api/mappings/<id>/`                    | Get specific mapping             |
| DELETE | `/api/mappings/<id>/`                    | Remove doctor from patient       |
| GET    | `/api/patients/<patient_id>/mappings/`   | Get all doctors for a patient    |

---

## Testing

Use **Postman** or `curl` to test endpoints. Example:

```bash
curl -X POST http://localhost:8000/api/auth/register/ \
  -H "Content-Type: application/json" \
  -d '{"username": "tushar", "email": "tusharrai818@gmail.com", "password": "securepassword"}'
```

---

## Notes

- All patient-related endpoints are scoped to the authenticated user.  
- Doctor endpoints are globally accessible to authenticated users.  
- Duplicate doctor-patient mappings are prevented via validation.

## License

This project is licensed under the MIT License - see the See the [LICENSE](LICENSE) file for details.
