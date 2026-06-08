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
- Postgres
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

Image 1- Reservation Created
<img width="1000" height="800" alt="ReservationCreated" src="https://github.com/user-attachments/assets/e7475295-ab47-4403-9295-8f6672ab48c3" />

Image 2- overbooking
<img width="1588" height="973" alt="Overbooking" src="https://github.com/user-attachments/assets/910c0181-f9ba-4875-b5a1-dbd69f6e3d0e" />

Image 3- Cancellation
<img width="1581" height="973" alt="Cancellation" src="https://github.com/user-attachments/assets/752954a3-bafe-459e-8574-a4bed0268870" />

