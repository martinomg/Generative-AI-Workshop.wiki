## Ejemplos de JSON Schema

https://json-schema.org/learn/miscellaneous-examples#regular-expression-pattern


## Extracción de JSON

https://www.npmjs.com/package/log-parsed-json

```bash
yarn add log-parsed-json
```


## JSON schema validator

https://ajv.js.org/guide/getting-started.html

```bash
yarn add ajv
```

```js
import Ajv from 'ajv'

const validate_json_schema = (schema,validatedItem,options = {

  allErrors: false,
  removeAdditional: false,
  useDefaults: false,
  coerceTypes: false,

  strict: undefined,
  strictSchema: true,
  strictNumbers: true,
  strictTypes: "log",
  strictTuples: "log",
  strictRequired: false,
  allowUnionTypes: false,
  allowMatchingProperties: false,
  validateFormats: true,
  $data: false,
  verbose: false,
  discriminator: false, 
  unicodeRegExp: true, 
  timestamp: undefined, 
  parseDate: false, 
  allowDate: false, 
  int32range: true, 
  $comment: false,
  formats: {},
  keywords: {},
  schemas: {},
  logger: undefined,
  loadSchema: undefined,
  meta: true,
  validateSchema: true,
  addUsedSchema: true,
  inlineRefs: true,
  passContext: false,
  loopRequired: 200,
  loopEnum: 200,
  ownProperties: false,
  multipleOfPrecision: undefined,
  messages: true,
  uriResolver: undefined,
  code: {
    es5: false,
    esm: false,
    lines: false,
    source: false,
    process: undefined,
    optimize: true,
    regExp: RegExp
  },
}) => {

    const ajv = new Ajv(options)
    const result = {
        data: validatedItem,
        result: null,
        errors: null,
    }
    
    try {
        result.result = ajv.validate(schema, validatedItem)
    } catch (error) {
        console.error('@validate_json_schema schema error', error)
    } finally {
        if(ajv.errors){
            result.errors = ajv.errors
        }
    }

    return result;
}


export default validate_json_schema;



```


## Generador de JSON schema
https://transform.tools/json-to-json-schema

## Integración de JSON schema en OpenAI

https://platform.openai.com/docs/guides/structured-outputs/examples

