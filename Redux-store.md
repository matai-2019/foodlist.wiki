Initial state and overall structure:

```js
{
  foods: [ ], // when populated, is an array of objects
  categories: [] // when populated, is an array of objects
  foodDetails: { }, // when populated, contains properties of an individual food
  info: {
    pending: false,  // boolean
    error: null // null or string containing error message if error
  }
}
```