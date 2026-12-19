# ScrapMitra

A comprehensive scrap management and marketplace platform built with Django REST Framework and React with TypeScript.

## Project Structure

```
scrapmitra/
├── backend/              # Django REST API
│   ├── config/          # Django configuration
│   │   └── settings/    # Environment-specific settings
│   ├── accounts/        # User authentication & management
│   ├── businesses/      # Business profiles
│   ├── pickups/         # Pickup scheduling
│   ├── inventory/       # Inventory management
│   ├── marketplace/     # Marketplace functionality
│   ├── notifications/   # Notification system
│   ├── reviews/         # Review & rating system
│   ├── complaints/      # Complaint management
│   └── analytics/       # Analytics & reporting
└── frontend/            # React TypeScript application
    └── src/
        ├── components/  # Reusable components
        ├── features/    # Feature-based modules
        ├── hooks/       # Custom React hooks
        ├── layouts/     # Layout components
        ├── pages/       # Page components
        ├── routes/      # Route configuration
        ├── schemas/     # Validation schemas
        ├── services/    # API services
        ├── types/       # TypeScript types
        └── utils/       # Utility functions
```

## Tech Stack

### Backend
- Django 5.x
- Django REST Framework
- PostgreSQL
- Redis
- JWT Authentication

### Frontend
- React 18+ with TypeScript
- Vite
- TailwindCSS
- React Query
- React Router
- Zod (validation)
- Framer Motion (animations)
- Leaflet (maps)
- Recharts (data visualization)

## Setup Instructions

### Prerequisites
- Python 3.11+
- Node.js 20+
- PostgreSQL 16+
- Redis 7+

### Backend Setup

1. Create and activate virtual environment:
```bash
cd backend
python -m venv venv
venv\Scripts\activate  # Windows
source venv/bin/activate  # Linux/Mac
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Configure environment:
```bash
cp .env.example .env
# Edit .env with your settings
```

4. Run migrations:
```bash
python manage.py migrate
```

5. Create superuser:
```bash
python manage.py createsuperuser
```

6. Start development server:
```bash
python manage.py runserver
```

### Frontend Setup

1. Install dependencies:
```bash
cd frontend
npm install
```

2. Configure environment:
```bash
cp .env.example .env
# Edit .env with your API URL
```

3. Start development server:
```bash
npm run dev
```

### Docker Setup

Run with Docker Compose:
```bash
docker-compose up --build
```

## Development

- Backend API: http://localhost:8000
- Frontend: http://localhost:5173
- API Documentation: http://localhost:8000/api/docs/

## Django Apps

- **accounts**: User authentication, registration, and profile management
- **businesses**: Business profile and verification
- **pickups**: Pickup request scheduling and management
- **inventory**: Scrap inventory tracking
- **marketplace**: Buy/sell marketplace functionality
- **notifications**: Real-time notification system
- **reviews**: Rating and review system
- **complaints**: Complaint filing and resolution
- **analytics**: Data analytics and reporting

## License

Proprietary
