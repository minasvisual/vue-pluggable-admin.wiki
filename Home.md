Welcome to the vue-pluggable-admin wiki!

Inspired on Md-crud angular of ClassHP - [https://github.com/ClassHP/md-crud](https://github.com/ClassHP/md-crud)

# Basics 

### Installation on Vue

```shell
npm install vue3-pluggable-admin @formkit/vue
```

index.html (Tailwind CSS basic styles)
```html
<head>
  <script src="https://cdn.tailwindcss.com?plugins=forms"></script>
  ...
</head>
```

main.ts
```ts
import 'vue3-pluggable-admin/dist/vue3-pluggable-admin.css'
import { CustomInputs, CustomPlugins, Pluggable } from 'vue3-pluggable-admin';
import { plugin, defaultConfig } from '@formkit/vue'

//After const app = createApp(App)
app.use(plugin, defaultConfig({
  inputs:{
    ...CustomInputs // Add custom pluggable inputs 
    // you can add yours: check docs https://formkit.com/guides/create-a-custom-input
  },
  plugins:{
    ...CustomPlugins,// Add custom pluggable plugins
    // you can add yours: check docs https://formkit.com/guides/create-a-custom-input
  }
}))
app.use(Pluggable)
```

app.vue
```vue
<template>
  <main class="w-full m-auto">
    <CrudTable :model="schema" @create="e => setData(e.row)" @edit="e => setData(e.row)" />

    <div class="p-4" v-if="data">
      <button @click="e => setData(null)">X</button>
      <CrudForm
        :model="schema"  
        :data="data"  
      />
    </div>
  </main>
</template>

<script setup lang="ts">  
  import { ref, nextTick } from 'vue'  
  const data = ref()

  // See full schema docs: https://github.com/minasvisual/vue-pluggable-admin/wiki/Schema 
  const schema = {
    properties:[
      {
        "name": "name",
        "label": "Name",
        "config": {
          "grid": true
        }
      }
    ],
    api:{
      "rootApi": "https://jsonplaceholder.typicode.com/users",
      "pagination":{
        "local": true
      }
    }
  }

  function setData (newVal) {
    data.value = null
    nextTick(() => {
      data.value = newVal
    })
  }
</script>
```
