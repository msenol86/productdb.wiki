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




# API Guide
## Avaiable Type API urls
### /get_type/\<type_label\>
Example: 
* /get_type/book_v1

Result: 
```javascript
{
  "result": {
    "meta": {
      "extends": {
        "name": "product",
        "version": 1
      },
      "name": "book",
      "version": 1
    }
  }
}
```
### /get_children_types/\<type_label\>
Example:
* /get_type/product_v1

Result:
```javascript
{
  "result": [
    {
      "meta": {
        "extends": {
          "name": "product",
          "version": 1
        },
        "name": "book",
        "version": 1
      }
    },
    {
      "meta": {
        "extends": {
          "name": "product",
          "version": 1
        },
        "name": "electronics",
        "version": 1
      }
    }
  ]
}
```

### /get_parent_type/\<type_label\>

Example: /get_parent_type/book_v1

```javascript
{
  "result": {
    "meta": {
      "extends": "",
      "name": "product",
      "version": 1
    }
  }
}
````