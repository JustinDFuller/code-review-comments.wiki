These code review comments are intended to replace common Pull Request and Code Review comments with a standard link and examples.

## Distinct If Statements

Instead of:

```js
if (canShow && !(disabled || loading)) {
  return <MyComponent />
}

return null
```

Split apart the if statement for clarity:

```js
if (disabled || loading) {
  return null
}

if (canShow) {
  return <MyComponent />
}

return null
```

Reason: Yes, this takes up more space on the page. Yes, this repeats the `return null` line. But, this is trades verbosity for clarity. It should be easier to read and reason about.