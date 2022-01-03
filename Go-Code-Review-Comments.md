These code review comments are intended to replace common Pull Request and Code Review comments with a standard link and examples.

It is meant to extend https://github.com/golang/go/wiki/CodeReviewComments

## Use initialization statements in `if` blocks

Instead of:
```go
err := myFunction()
if err != nil {
  return err
}
```

Use the `if` statements initialization statement:
```go
if err := myFunction(); err != nil {
  return err
}
```

This decreases the scope of the `err` variable, limiting it to only the `if` statement.

## Wrap errors

When returning an error, wrap it to add detail to the error chain.

Instead of:
```go
if err := myFunction(); err != nil {
  return err
}

// outputs, "error opening file system"
```

Use the [errors](https://pkg.go.dev/github.com/pkg/errors#Wrap) package's `Wrap` method:
```go
if err := myFunction(); err != nil {
  return errors.Wrap(err, "error starting server")
}

// outputs, "error starting server: error opening file system"
```
