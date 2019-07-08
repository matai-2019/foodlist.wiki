## Foods Routes 
All routes prefixed with `/api/v1/foods`.

### GET `/`
Returns the list of foods for populating the main page, e.g:
```js
[
  {
    "id": 1,
    "name": "Lamb",
    "food_group_id": 5
  },
  {
    "id": 3,
    "name": "Peanut",
    "food_group_id": 2
  },
  ...
]
```

### GET `/:id`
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

### PUT `/edit/:id`
Edits a detailed object for the given `id`.

### PUT `/new`
Creates a detailed object.


## Categories Routes 
All routes prefixed with `/api/v1/categories`.


### GET `/meat`
Returns the list of foods by category for populating the category page, e.g:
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

### GET `/fruit`
Returns the list of foods by category for populating the category page, e.g:
```js
[
  {
    "id": 16,
    "name": "Tomatoes",
    "food_group_id": 1
  },
  {
    "id": 22,
    "name": "Apples",
    "food_group_id": 1
  },
  ...
]
```

### GET `/grains`
Returns the list of foods by category for populating the category page, e.g:
```js
[
  {
    "id": 13,
    "name": "Rice",
    "food_group_id": 3
  },
  {
    "id": 15,
    "name": "Lentils",
    "food_group_id": 3
  },
  ...
]
```

### GET `/vege`
Returns the list of foods by category for populating the category page, e.g:
```js
[
  {
    "id": 4,
    "name": 'Broccoli',
    "food_group_id": 2 
  },
  {
    "id": 14,
    "name": "Potatoes",
    "food_group_id": 2
  },
  ...
]
```
