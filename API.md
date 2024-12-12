# Strings

Jsg allows you to easily define string type JSON elements through `jsg.string()`.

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