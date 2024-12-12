# Booleans

Use `jsg.boolean()` to define boolean type JSON elements.

**TypeScript**
```ts
jsg.boolean()
  .const(false) // An instance validates successfully against this keyword if its value is equal to the value of the keyword.
```

**JSON**
```json
{
  "type": "boolean",
  "const": false
}
```

# Strings

Use `jsg.string()` to define string type JSON elements.

**TypeScript**
```ts
jsg.string()
  .maxLentgh(255)       // The maximum length of a string
  .minLentgh(3)         // The minimum length of a string
  .pattern('^[a-zA-Z]') // A regular expression to match the string against
```

**JSON**
```json
{
  "type": "string",
  "maxLength": 255,
  "minLength": 3,
  "pattern": "^[a-zA-Z]"
}
```