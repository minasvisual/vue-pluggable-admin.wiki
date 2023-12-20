# Table row configuration

### General
```
{
  "name": "id",
  "config":{
    "grid": true,                       // Show on grid true|false
    "sort": 1                           // Sort column order
    "label": "ID"                       // Column label overwrite (def: field label)
    "type": "html"                      // Cell type (see below options)
    "options": []                       // input options (select|autocomplete)
    "sorter": true                      // column sorter table (def: true)
    "filter": {                         // column filter table (def: true) - object modify input type 
       "type": "number" 
    }     
  }
}
```

# Row types options
#### text (default)
```
{
  "name": "id",
  "config":{
    "grid": true
  }
}
```
#### html
- Render field value as html on grid table
```
{
  "name": "description",
  "config":{
    "grid": true,
    "type": "html" // value of field description will be rendered as html
  }
}
```
#### object
- Render object sublevel values
```
{
  "name": "address", 
  "config":{
    "grid": true,
    "type": "object",
    "action":{
       "name": "street" // render address.street value
    }
  }
}
```
#### date
- Render date formated values
```
{
  "name": "created_at", 
  "config":{
    "grid": true,
    "type": "date",
    "action":{
       "format": "MM/DD/YYYY HH:mm",  // optional | moment js format query
       "from": "DD/MM/YYYY HH:mm:ss", // optional | from format (if original value is not ISO)
       "utc": false                   // optional | if should render as UTC
    }
  }
}
```
#### expression
- Render template string as html - template(' ... ')({ data, row, cell })
  - data: field value
  - row: all grid row values (ex: row.id)
  - cell: field configuration (ex: cell.key, cell.name, cell.label, cell.type)

Docs https://lodash.com/docs/4.17.15#template
```
{
  "name": "name", 
  "config":{
    "grid": true,
    "type": "expression",
    "action":{
       "template": "Hello ${data}" // render html interpolation
    }
  }
}
```
#### link
- Render html link 
```
{
  "name": "website", 
  "config":{
    "grid": true,
    "type": "link",
    "action":{
       "handler": "https://mantovaniarts.com",
       "target": "_self",                      | optional
       "label": "Click ${data}"                | optional - render template string if exists
    }
  }
}
```
#### select
- Render selected value if exists
```
{
  "name": "user_id", 
  "type": "select",
  "options":[],
  "model":{
    "api":{
      "rootApi": 'https://fakestoreapi.com/users',
      "fieldValue": 'id',
      "fieldLabel": 'username'
    }
  },
  "config":{
    "grid": true,
    "type": "select", // automatically get options field or you can set custom values 
  }
}
```
#### toggle
- Render toggle input
```
{
  "name": "status", 
  "config":{
    "grid": true,
    "type": "toggle"
  }
}
```
#### image
- Render image thumb and modal preview
```
{
  "name": "cover",
  "config":{
    "grid": true,
    "type": "image", // value of field will be defined as image src 
  }
}
```
#### tags
- Render json array as tags
```
{
  "name": "tags",
  "config":{
    "grid": true,
    "type": "tags", // '["tag1","tag2"]'
  }
}
```
#### belongsTo
- Render json array as tags
```
{
  "name": "user_id",
  "model":{
    "api":{
      "rootApi": 'https://fakestoreapi.com/users',
      "fieldValue": 'id',
      "fieldLabel": 'username'
    }
  },
  "config":{
    "grid": true,
    "type": "belongsTo", // get relation by http request 
  }
}
```