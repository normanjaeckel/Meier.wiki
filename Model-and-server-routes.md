Model might look like this:

```json
{
  "campaigns": {
    "42": {
      "title": "Herbstprojektwoche",
    },
  },
  "days": {
    "1": {
      "campaign": 42,
      "title": "Erster Tag (Dienstag)",
      "events": {
        "25": [15, 28, 33],
        "26": [1, 2, 3, 4],
      },
    },
    "2": {
      "campaign": 42,
      "title": "Zweiter Tag (Mittwoch)",
      "events": {
        "25": [76, 1, 2, 3],
        "26": [5, 6, 7, 8, 9],
      },
    },
  },
  "events": {
    "25": {
      "campaign": 42,
      "title": "Kochen",
      "capacity": 12,
      "maxNumOfspecialPupils": 3,
    },
    "26": {
      "campaign": 42,
      "title": "Tanzen",
      "capacity": 16,
      "maxNumOfspecialPupils": 1,
    },
  },
  "pupils": {
    "76": {
      "campaign": 42,
      "name": "Max Mustermann",
      "class": "2b",
      "special": false,
      "choices": "TODO - Some Object here."
    },
  },
}
```

- `GET /` should return the client
- `GET /api/data` should return full data, maybe some references are resolved
- `POST /api/campaign`should create a new campaign and some empty days and should accept e. g. `{"title": "Example title of the campaign", "days": ["Tag 1", "Tag 2"]}` and return e. g. `{"id": 42}`
- `POST /api/campaign/42/update` should update the campaing (all fields)
- `POST /api/campaign/42/delete` should delete the campaign and all related days, events and pupils.
- `POST /api/day` should create a new day in the given campaign
- `POST /api/day/2/update` should update the day (all fields except the campain field)
- `POST /api/day/2/delete` should delete the day
- `POST /api/event` should create a new event in the given campaign
- `POST /api/event/25/update` should update the event (all fields except the campain field)
- `POST /api/event/25/delete` should update the event
- `POST /api/pupil` should create a new pupil in the given campaign
- `POST /api/pupil/76/update` should update the pupil (all fields except the campain field)
- `POST /api/pupil/76/delete` should delete the pupil