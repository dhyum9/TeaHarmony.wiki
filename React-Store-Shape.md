This project utilizes Redux for managing state. The utilized store shape for managing state is represented below.

## Overall Shape: {Teas, Notes}

```js
store = {
  session: {},

  teas: {
    allTeas: {
      [teaId]: {
        teaData,
      },
    },
    singleTea: {
      teaData,
    },
  },

  notes: {
    tea: {
      [noteId]: {
        noteData,
        user: {
          userData,
        },
      },
    },
    user: {
      [noteId]: {
        noteData,
        user: {
          userData,
        },
        tea: {
          teaData,
        },
      },
    },
  }
};
```
