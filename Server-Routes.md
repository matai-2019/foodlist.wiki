All routes prefixed with `/api/v1/`.

### GET /foods
Returns the list of foods for populating the main page, e.g:
```js
[
  {
    "id": 1,
    "name": "Lamb",
    "food_group_id": 5
  },
  {
    "id": 2,
    "name": "Beef",
    "food_group_id": 5
  },
  ...
]
```

### GET /foods/:id
Returns a detailed object for the given `id`, e.g:
```js
{
  "id": 3,
  "name": "Turkey",
  "food_group": "meat",
  "carbon_output": 403,
  "water_usage": 52
}
```