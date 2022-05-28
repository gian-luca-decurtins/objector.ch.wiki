## Application Data Model

The project has the following models:

- `User`
  - Objektor users, built with Django's `AbstractUser` model. Users can have roles within Organizations, Teams, and Locations.
- `Groups`
  - Groups of users. Groups can have permissions within multiple `Locations` or `Objekts`.
- `Location`
  - Location, the top entity.
- `Objekt`
  - Objekt; each can be associated with a single `Location`.
- `Task`
  - Task; each is associated with a single `Objekt`.
- `Journal`
  - Journal; each change to the task is associated with a single `Task`.


### Model hierarchy

```
  User      Location
    1           1
    |           |
    n           n
  Group      Objekt 1 - n Sensor
                1            1
                |            |
                n            n
              Task        Trigger
                1
                |
                n
             Journal
```