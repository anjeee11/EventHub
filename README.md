# EventHub

EventHub is a REST API built with Django and Django REST Framework for managing events and seat reservations.

## Features

- Create, view, update, and delete events
- Reserve seats for events
- Cancel reservations
- Prevent overbooking
- Filter events by status and venue
- Filter reservations by event
- Request logging middleware

## Tech Stack

- Python
- Django
- Django REST Framework
- SQLite
- Postman

## Setup

```bash
git clone <repository-url>

cd EventHub

python -m venv venv

venv\Scripts\activate

pip install -r requirements.txt

python manage.py migrate

python manage.py runserver
```

## API Endpoints

### Events

- `GET /api/events/`
- `POST /api/events/`
- `GET /api/events/{id}/`
- `PUT /api/events/{id}/`
- `DELETE /api/events/{id}/`
- `GET /api/events/?status=upcoming`
- `GET /api/events/?venue=bangalore`

### Reservations

- `GET /api/reservations/`
- `POST /api/reservations/`
- `GET /api/reservations/{id}/`
- `GET /api/reservations/?event_id=1`
- `POST /api/reservations/{id}/cancel/`

## Design Decision

I implemented seat deduction inside the `ReservationSerializer.create()` method instead of the ViewSet. This keeps reservation creation and seat availability updates in one place, making the business logic easier to maintain and test. In a production environment, this operation would be wrapped in `transaction.atomic()` to prevent race conditions during concurrent bookings.

## Testing

The API was tested using Postman for:

- Event creation
- Event filtering
- Reservation creation
- Overbooking prevention
- Reservation cancellation
- Seat restoration after cancellation
  
<img width="1586" height="937" alt="ReservationCreated" src="https://github.com/user-attachments/assets/e7475295-ab47-4403-9295-8f6672ab48c3" />

  
