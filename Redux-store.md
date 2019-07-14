Initial state and overall structure:

```js
{
  foods: [ ], // when populated, is an array of objects
  categories: [] // when populated, is an array of objects
  foodDetails: { }, // when populated, contains properties of an individual food,
  search: {
    searchTerm: '', // when populated, contains input from search bar
    searchResults: [], // when populated, is an array of objects
  },
  sortType: '', // when populated, contains string name of the sort type used
  info: {
    pending: false,  // boolean
    error: null // null or string containing error message if error
  }
}
```