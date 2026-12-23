# EventHub

A backend API for browsing events, reserving seats and cancelling reservations, built with Django and Django REST Framework.

## How to run

Requires Python 3.12 or newer.

```bash
python -m venv venv
venv\Scripts\activate        # Mac/Linux: source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

API base URL: http://127.0.0.1:8000/api/

## Endpoints

| Method | URL | What it does |
|---|---|---|
| GET | /api/events/ | List events (filters: `?status=`, `?venue=`) |
| POST | /api/events/ | Create an event |
| GET | /api/events/{id}/ | Get one event |
| PUT / PATCH | /api/events/{id}/ | Update an event |
| DELETE | /api/events/{id}/ | Delete an event and its reservations |
| GET | /api/reservations/ | List reservations (filter: `?event_id=`) |
| POST | /api/reservations/ | Reserve seats |
| GET | /api/reservations/{id}/ | Get one reservation |
| PUT / PATCH | /api/reservations/{id}/ | Update a reservation |
| DELETE | /api/reservations/{id}/ | Delete a reservation |
| POST | /api/reservations/{id}/cancel/ | Cancel and return the seats |

## Design decision

Cancelling a reservation changes its status to `cancelled` instead of deleting the row. This keeps the booking history, and prevents the same seats from being returned twice.

## Known limitations

- Two simultaneous requests could book the same last seat. `transaction.atomic()` with row locking would fix this.
- Updating or deleting a reservation does not adjust the event's seats.
- A partial update (PATCH) of a reservation without `event` returns a server error.
- A partial update of only `available_seats` on an event is rejected.

## Screenshots

See the `screenshots` folder.