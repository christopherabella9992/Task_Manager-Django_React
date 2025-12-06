# Task Manager (Django + React)

Developed by Christopher Abella

A full-stack task management app with a Django REST backend and a React frontend.

## Project Structure
```
Task_Manager-Django_React/
├── backend/    # Django backend (API, models, etc.)
├── frontend/   # React frontend (UI)
```

---

## Backend Setup (Django)
1. Open a terminal and navigate to the `backend` directory:
    ```bash
    cd backend
    ```
2. (Recommended) Create a virtual environment:
    ```bash
    python -m venv venv
    # Activate it:
    # On Windows:
    venv\Scripts\activate
    # On Mac/Linux:
    source venv/bin/activate
    ```
3. Install dependencies:
    ```bash
    pip install django djangorestframework django-cors-headers
    ```
4. Run migrations:
    ```bash
    python manage.py migrate
    ```
5. Run the backend server:
    ```bash
    python manage.py runserver
    ```
    The default server runs at [http://localhost:8000](http://localhost:8000)

---

## Frontend Setup (React)
1. Open a new terminal and navigate to the `frontend` directory:
    ```bash
    cd frontend
    ```
2. Install Node.js dependencies:
    ```bash
    npm install
    ```
3. Run the React development server:
    ```bash
    npm start
    ```
    The app is available at [http://localhost:3000](http://localhost:3000)

---

## API Endpoint Summary

All API endpoints are under `/api/` and use REST conventions. Core resource: **task**

- **List Tasks:**
  - `GET /api/task/`
- **Retrieve a Task:**
  - `GET /api/task/{id}/`
- **Create a Task:**
  - `POST /api/task/` (JSON: `title`, `description`, `completed (optional)`)
- **Update a Task:**
  - `PUT /api/task/{id}/`
- **Partial Update:**
  - `PATCH /api/task/{id}/`
- **Delete a Task:**
  - `DELETE /api/task/{id}/`

**Task object schema:**
```json
{
  "id": int,
  "title": string,
  "description": string,
  "completed": boolean
}
```

---

## Additional Notes & Assumptions
- CORS is enabled so the React frontend can access the Django backend.
- Default SQLite is used for local development.
- Make sure both frontend and backend servers are running for full functionality.
- Login/authentication may not be included in the default setup.
- For production, update security settings in `backend/settings.py`.

---

*Developed by Christopher Abella, 2025*
