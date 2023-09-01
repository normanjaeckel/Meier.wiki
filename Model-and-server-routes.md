Model might look like this:

```json
{
  "campaigns": {
    "42": {
      "title": "Herbstprojektwoche",
      "days": {
        "1": {
          "title": "Erster Tag (Dienstag)",
          "events": {
            "25": [15, 28, 33],
            "26": [1, 2, 3, 4],
          },
        },
        "2": {
          "title": "Zweiter Tag (Mittwoch)",
          "events": {
            "25": [1, 2, 3],
            "26": [5, 6, 7, 8, 9],
          },
        },
      },
      "events": {
        "25": {
          "title": "Kochen",
          "capacity": 12,
          "maxNumOfspecialPupils": 3,
        },
        "26": {
          "title": "Tanzen",
          "capacity": 16,
          "maxNumOfspecialPupils": 1,
        },
      },
      "pupils": {
        "76": {
          "name": "Max Mustermann",
          "class": "2b",
          "special": false,
          "choices": {}
        },
      },
    }
}
```

- `GET /` should return the client
- `GET /api/data` should return full data
- `POST /api/campaign`should create a new campaign and should accept e. g. `{"title": "Example title of the campaign"}` and return e. g. `{"id": 42}`
- `POST /api/campaign/42/update` should update the title
- `POST /api/campaign/42/delete` should delete the campaign
