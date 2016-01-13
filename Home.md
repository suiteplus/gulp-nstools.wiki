Ideas to Bundle!

## Bundle Properties

### `bundle.json`

| Property  | Type   |Description  | 
| ------ | ------------------- | ------------|
| `name` | `String` | Module Name. Default `path.basename(__dirname)`. |
| `sourceDir` | `String` | Source directory. Default `'${__dirname}/src'`. |
| `scripts` | `Array<String>` | File name of each script. Must be include in `'${sourceDir}/[script-name](.js)?'`. | 
| `externalRecords` | `Array<String>` | Records Type ID. | 

## Script Annotations

| Property  | Type   | Required | Description  | 
| ------ | --------- | ---------- | ------------|
| `@ns.id` | `String` | `true` |  Script ID. Max Length 10. | 
| `@ns.type` | `String` | `true` | Script type: `schedule`, `user-event`, `suitelet`, `restlet`, `client`. |
| `@ns.name` | `String` | `false` | Script Name. Default `nsId.replace(/_|-/g, ' ')` | 
| `@ns.libs` | `Array<String>` | `false` | File path of each script dependence. |
| `@ns.parameters` | `Array<String>` | `false` | List of parameters. |
| `@ns.records` | `Array<String>` | `false` | List of records that script will be applied. |

### Default Functions for Each SuiteScript

#### Client
* pageInit
* saveRecord

#### Restlet
* delete
* get
* post
* put

#### Schedule
* process

#### Suitelet
* execute

#### User Event
* beforeLoad
* beforeSubmit
* afterSubmit

### Example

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
##### SC-module1-main.js
```javascript
// @ns.id 'module_sc'
// @ns.type 'schedule'
'use strict';
module.exports = {
// ...
};
```