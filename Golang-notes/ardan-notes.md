#### session 6.1

1. NOTE: Accept interfaces (when needed), return concrete types

- Rule (Bill Kennedy, general rule): use interfaces as input
  types when it makes sense, but don't use interfaces as return
  types. Always return the concrete value.
- Start concrete. Use an interface parameter only when the
  function really needs to accept data based on what it can do
  (behavior), not what it is.
  "Don't design with interfaces, discover them." (Rob Pike)
- Why return concrete: don't pre-decouple data for the caller.
  Leave the decoupling to whoever needs it. The caller can use
  the concrete value directly, or assign it to an interface
  if they want to.
- We write interfaces because our own package/API needs them,
  not for others.
- Example from the course:
    Bad:  func WebAPI() http.Handler
    Good: func WebAPI() *http.ServeMux
  *http.ServeMux already implements http.Handler, so main can
  still use it as Handler: mux.WebAPI().
- Common exception: the error interface is returned everywhere.
- Go proverb: "Accept interfaces, return structs."


---


NOTE: Two kinds of polymorphism in Go

Definition (Bill): polymorphism means a piece of code changes its
behavior depending on the concrete data it is operating on.
In the end we always work with concrete data; it is the only thing
that is real.

1. Runtime polymorphism -> interfaces
   - We don't know the concrete data until runtime, so we don't
     know what the code will do until runtime.
   - Accepts data based on what it can do (behavior).
   - Default choice: usually easier to read and maintain.
   - Example: func Save(w io.Writer, data []byte) error

2. Compile-time polymorphism -> generics
   - Code is written for some type T; T is known at compile time.
   - Use it when an API takes any (empty interface) with no real
     type information, especially with a lot of reflect code.
   - Benefit: work with a concrete value of type T using normal
     Go syntax instead of the reflect API.
   - Example: func Max[T cmp.Ordered](a, b T) T

Rule: always start concrete. Choose the kind of polymorphism that
makes the code easier to read and maintain.
"Don't design with interfaces, discover them." (Rob Pike)


---


