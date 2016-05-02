Welcome to the productdb wiki!


Example Book Type:
```javascript
{
  "author": {
    "type": "string",
    "desc": "Title of Book"
  },
  "title": {
    "type": "string",
    "desc": "Title of Book"
  },
  "meta": {
    "name": "book",
    "version": 3,
    "extends": {
      "name": "book",
      "version": 2
    }
  }
}
```

Example product entry json for this type:

```javascript
{"type_name": "book", "type_version": 3, "author": "Tolkien", "title": "Lord of the Rings"}
```