This may not be productive at the moment, but I'll try to outline the structure of data in the system.

```js
{
  // top level concept: people
  people: {
    [id]: {
      name,
      avatar,
      // there are always X many, oldest are dropped
      posts: [
        {
          // ... TODO, or unstructured...
        }
      ]
    }
  }
}
```

Yeah, there really wasn't much to that, not sure what I expected at this stage.