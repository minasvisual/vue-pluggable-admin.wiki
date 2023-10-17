# Schema configuration to perform automatic CRUD

```
{
//
//Optional 
//
    "type": "grid",                             // View type opts: grid|form - default: grid - optional 
    "primaryKey": "id",                         // Default 'id' | Collection primary key 
    "canCreate": true                           // Default true | if false, remove create (plus) button
    "canEdit": true                             // Default true | if false, remove edit row button
    "canDelete": true                           // Default true | if false, remove delete row button
    "submit": true                              // Default true | if false, remove submit and cancel form buttons 
    "tableClasses": "p-5",                      // Define table tag additional classes
    "formClasses": "p-5",                       // Define form tag additional classes
//
// END Optional
//
    "properties": [                             // Form/Datatable properties
        {                                       // FormKit / Grid table schema
            "name": "id",                       // Data object index
            "label": "ID",                      // Visible label
            "type": "text",                     // Default 'text' | Formkit input type
            "ignore": false,                    // Default false  | Ignore field when form submitted (ex: ignore id when call update) 
            "options': []                       // For select, radio, checkbox, etc
            "config":{                          // Table grid config | Optional - See Table Page Docs
                "grid": true,                   // Visible in grid
                "sort": 0                       // Sort order in grid
                "type": "text",                 // Table cell format presenter - optional - def:text
                "sorter": false                 // Disable column Sorter grid
                "filter": false                 // Disable filter search in grid  Boolean/Object (change input config) - Def true
                "actions": {}                   // cell type options | see on each cell type schema docs
            }                                   
        } 
    ],
    "api": {                                        // Crud endpoint config
        "rootApi": "https://project.com/users",     // Endpoint base url - Required ( you can interpolate source using template {id} )
//
//Optional 
//
        "urlGet": "{query}",                        // Get all url expression | default ( {rootApi} + '/{querystrings}') 
        "urlGetById": "/{id}{query}",               // Get by id url expression | default ( def: {rootApi} + '/{primaryKey}{querystrings}') 
        "urlPost": "/",                             // Create url expression ( def: {rootApi} + '/')
        "urlPatch": "/{id}",                        // Update url expression ( def: {rootApi} + '/{id}') 
        "urlDelete": "/{id}",                       // Delete url expression ( def: {rootApi} + '/{id}')
        "methodGet": "GET",                         // Get all method (def: GET)
        "methodGetById": "GET",                     // Get One by id method (def: GET)
        "methodPost": "POST",                       // Create method (def: POST)
        "methodPatch": "PUT",                       // Update method (def: PUT)
        "methodDelete": "DELETE",                   // Delete method (def: DELETE)
        "getData": true                             // Use table resource prop intead automatic http request (def: true)
        "getDataById": true                         // Use form data prop instead automatic GetById http request (def: true)
        "wrapData": "results",                      // Get sublevel response data (ex response: { results: [...] } means 'results') - Optional
        "totalData": "count",                       // Get Count data field | if not exists is data.length by default
        "wrapDataById": "data",                     // Get sublevel response data of getById request (ex: { data: {...} } means 'data') - optional  
        "pagination": {                             // Query string settings | false,object | disabled/enabled pagination, page size select and filters
            "local": false,                         // paginate without http request if true | default false
            "pageField": "page",                    // pagination field | show/hide pagination numbers
            "limitField": "limit",                  // Data count limit field | show/hide page size select toogle  
            "sortField": "order",                   // Sort field
            "sortExp": "{prop},{sort}",             // Sort expression data to be interpolated (ex: '{prop},{sort}' means 'sort=id,desc')
            "sortAscChar": "asc",                   // Ascending sort character (def: 'asc')
            "sortDescChar": "desc",                 // Descending sort character (def: 'desc')
            "filterField": "filter|{prop}",         // Filter field (can use string or prop selected by form)
            "filterExp": "{prop},like,%{value}%"    // Field expression value
        },
        "params": {                                 // Fixed query string params | optional
            "limit": 15,
            "ga": "123-1224",
            "filter": ["john", "doe"]               // Multiple index query string (result in filter=john&filter=doe)
        },
        "headers":{                                 // Fixed headers params | optional
            "app-key": "qwertyuiop-asdfghjkls"
        },
        "body": {                                   // Default body on get requests (Used on graphql)
          query:"" 
        }                        
    }  
//
// END Optional
//
}
```