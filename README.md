# Sin

Go package providing error creation, manipulation, and the stringification of error chains into printable stack traces.

```go
import "github.com/PaulioRandall/sin-go"

func Example() {
	ErrNotFound := sin.Err("Player not found in database")
	ErrForPlayer := sin.Template("Regarding player '%s'")
	ErrForTable := sin.Template("Regarding table '%s'")

	err := ErrForPlayer.
		Fmt("Bob").
		Wrap(ErrNotFound).
		Causes(ErrForTable).
		Fmt("Players")

	fmt.Println(sin.StackString(err))
	// Output:
	// Regarding table 'Players'
	//	⤷ Regarding player 'Bob'
	//	⤷ Player not found in database
}
```
