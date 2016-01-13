Ideas to Bundle!

```
+-- gulpfile.js
+-- module1
|   +-- bundle.json
|   +-- src
|   |   +-- SC-module1-main.js
|   |   +-- user-event
|   |   |   +-- UE-module1-main.js
|   |   +-- client-module1-main.js
|   +-- tests
|   |   +-- module1-main-test.js
|   +-- records
|   |   +-- module-record-metadata.json
```

##### bundle.json
```json
{
  "name": "module1",
  "scripts": [
    "SC-module1-main"
    "user-event/UE-module1-main"
    "client-module1-main"
 ]
}
```