# Style Stuff

## Use 1 line instead of 2

```go
// Instead of
err := SomeFunction()
if err != nil {
  return err
}

// do
if err := SomeFunction(); err != nil {
  return err
}
```

# Type Stuff

## Asserting interface implementations

```go
// go doesn't have an explicit `implements` keyword, so instead do

type MyCoolType struct {
  // some fields
}

var _ = interface {
  fmt.Stringer
  json.Marshaler
  json.Unmarshaler
}((*MyCoolType)(nil))

// This will cause the compiler to check that *MyCoolType implements all the listed interfaces.
```