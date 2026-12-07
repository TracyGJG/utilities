# Tools

- [copyText](#copytext)
- [decolour](#decolour)
- [enumerate](#enumerate)
- [generateEnums](#generateenums)
- [match](#match)
- [pasteText](#pasteText)
- [sleep](#sleep)

- [Index](../README.md)

---

## [copyText](:#copytext)

Copies the given text string to the browser's clipboard.

### Parameters

- string: text to be copied to the clipboard.

### Return Value

None.

## [decolour](:#decolour)

Enables execution of an asynchronous function, followed by synchronous code, without the need make the calling function async or await the async function.

### Parameters

- asyncFn: The asynchronous function to be executed.
- syncFn: The synchronous function be called with the result of the asynchronous operation.

## [enumerate](:#enumerate)

Extracts keys from the source to construct an object of enumerated values. The value of each enumeration can be the same as the original key or a number increamenting from 0.
Options enable the enumeration keys to be converted to GLOBAL_CASE, or configure the values as numeric.

### Use Cases

1. Create an object from an array of strings to be used as an Enumeration set.
2. Create a lookup object of constants (strings) that map to properties of a function map object.

### Parameters

- source: an array or object to be used to extract the enumeration labels and values.
- options: an optional structure used to instruct the function of its behaviour.
- constantProperties: Boolean flag; true to convert, false (default) to leave as is.
- numericValues: Boolean flag: true to provide incremental numeric values, false (default) to use the original keys.

### Return Value

An object containing the enumerated values.

### Exceptions

| Code |                            Description                            |
| :--: | :---------------------------------------------------------------: |
| E-IS |   _The source argument supplied is not an Array or an Object._    |
| E-NS | _The source argument supplied is not populated with string keys._ |
| E-NR |         _The option 'option' is not a recognised option._         |
| E-NB |           _The option 'option' is not a Boolean value._           |

## [generateEnums](:#generateenums)

Creates an object containing a collection of Enumerated values taken from a JSON stringified object.

### Usage

```javascript
const { shortDays, shortMonths, longDays, longMonths } = generateEnums(`{
  "shortDays": { "Sun": 0, "Mon": 1, "Tue": 2, "Wed": 3, "Thu": 4, "Fri": 5, "Sat": 6},
  "longDays": { "Sunday": 0, "Monday": 1, "Tuesday": 2, "Wednesday": 3,
    "Thursday": 4, "Friday": 5, "Saturday": 6}
}`);
```

### Parameters

- enumJson: a JSON stringified object containing arrays and/or objects to be used to extract the enumeration labels and values.

* options - an optional structure used to instruct the function of its behaviour.
  - constantProperties - Boolean flag; true to convert, false (default) to leave as is.
  - numericValues - Boolean flag: true to provide incremental numeric values, false (default) to use the original keys.

### Return Value

An object is returned containing a collection of enumerated data values for destructuring.

## [match](:#match)

Creates a lookup function of a collection of key:value pairs, with the first pair used a default.

### Parameters

- ...patterns: a list of key/value objects.

### Return Value

A lookup function that returns the value for a given key, with the fallback of the first value.

## [pasteText](:#pastetext)

Copies text from the clipboard and returns it. This is an asynchronous operation.

### Parameters

None.

### Return Value

The text from the clipboard.

## [sleep](:#sleep)

Delays processing of the current thread or a set period of time (approximately.)

### Parameters

- ms: delay in milliseconds (1/1000th of a second)

### Return Value

None
