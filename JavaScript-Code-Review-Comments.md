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