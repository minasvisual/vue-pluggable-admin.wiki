# form configuration CRUD

## Basic Inputs
Docs: [https://formkit.com/inputs](https://formkit.com/inputs)

## Aditional inputs
- Installation:
```
import { CustomInputs, Pluggable } from 'vue3-pluggable-admin';
app.use(plugin, defaultConfig({
  inputs:{
    ...CustomInputs // Add custom pluggable inputs 
    // you can add yours: check docs https://formkit.com/guides/create-a-custom-input
  }
}))
app.use(Pluggable)
```

#### autocomplete
- Search data from api source and populate dropdown
``` 
{
	"name": "user",
	"type": "autocomplete", 
	"model": {
      "api": {
          "rootApi": "https://jsonplaceholder.typicode.com/users",
          "fieldLabel": "username",
          "fieldValue": "id"
      }
	}
}
``` 
#### currency
Currency input, that transforms 9,99 to 9.99 float output. 
- slots are optional
```
{
  name: 'amount',
  label: 'Currency',
  type: 'currency',
  slots:{
  	prefix: 'R$',
    suffix: 'total'
  }
}
```
#### dynamic
- Similar to autocomplete, dynamic list data to endpoint to a select field
```
{
  name: 'users',
  label: 'Users',
  type: 'dynamic',  
  model:{
    api:{
      rootApi: 'https://fakestoreapi.com/users',
      fieldValue: 'id',
      fieldLabel: 'username'
    }
  }
}
```
#### Multiple
- Similar to dynamic, multiple list data of endpoint to a filtable grid to multiple checkboxes selections
```
{
  name: 'users',
  label: 'Users',
  type: 'multiple',  
  options:[],
  model:{
    api:{
      rootApi: 'https://fakestoreapi.com/users',
      fieldValue: 'id',
      fieldLabel: 'username'
    }
  }
}
```
#### image
Show image thumb and url input to change data 
```
 {
   name: 'avatar',
   label: 'Avatar',
   type: 'image'
 }
```
On upload mode, you can configure upload to your filemanager

optional attributes:
- baseUrl: base url of your file store domain to show thumb
```
 {
   name: 'avatar',
   label: 'Avatar',
   type: 'image',
   baseUrl: 'https://myaccount.clournary.com',
   model:{
     api:{
       rootApi: 'http://mybackend.com/upload',
       wrapData: '[0].src', 
     }
   },
 }
```

#### Object
Dynamic management object key/values
``` 
{
   "name": "meta",
   "type": "object"
}
``` 

#### tags
Array, Json tags field, to manage array data on input/output form	

Additional props:
- output: string - output format submited (json|object)

```
{
  name: 'tags',
  label: 'Tags',
  type: 'tags',
  output: 'json'
}

```
#### toggle
Boolean / tiny int field - accept 1/0 or true/false

Additional props:
- readonly: boolean - if true set as disabled toggle
```
{
  "name": "status",
  "label": "Toggle",
  "type": "toggle",
  "readonly": true
}
```

#### hasMany (repeater)
Set array Collection or array of strings to input 

- Collection mode (generate array of objects
```
{
  name: 'users',
  label: 'Users',
  type: 'hasMany',
  schema: [
    {
	    name: 'name'
    },
    {
    	name: 'email' 
    }
  ]
}
```
- Inline mode (generate Array of strings)
```
{
  name: 'users',
  label: 'Users',
  type: 'hasMany',
  inline: true,
  schema: [ 
    {
    	name: 'email' 
    }
  ]
}
``` 

#### grid
Generate nested selectable grid to select multiple collection items
```
{
  name: 'carts',
  label: 'Carts',
  type: 'grid',
  onCreate: e => console.log('grid evt', e),
  onEdit: e => console.log('grid evt', e),
  model: {
  	properties:[
      {
        name: "id",
        config:{
       	  grid: true
        }
      },
      {
      	name: "username",
        config:{
       	  grid: true
        }
      }
    ],
    api:{
      rootApi: "https://jsonplaceholder.typicode.com/users"
    }
  }
}
```

#### Nested Form
Generate a subform to receive parent data to be submitted.
```
{
  name: 'address',
  label: 'Address',
  type: 'subform',
  onCreate: e => console.log('grid evt', e),
  onEdit: e => console.log('grid evt', e),
  model: {
  	properties:[
      {
        name: "street"
      },
      {
      	name: "number"
      }
    ],
    api:{
      rootApi: "https://jsonplaceholder.typicode.com/users/1"
    }
  }
}
```

#### Nested flows 
Generate a sub crud to receive parent data to be managed.
```
{
  "$cmp": "CrudFlow",
  props:{ 
    schema: {
      domain: "project1", // To use nested auth, set same domain as root form
      properties:[
        {
          name: "id"
        },
        {
      	  name: "username"
        }
      ],
      api:{
        rootApi: "https://jsonplaceholder.typicode.com/users/{data.id}" // to use root data, interpolate {date.XXX}
      }
    }
  }
}
```