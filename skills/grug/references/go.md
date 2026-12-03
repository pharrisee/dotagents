# Go addendum

Effective Go idioms and concurrency rules; read alongside the grug core whenever the work is Go.

## Idioms

- Run `gofmt`/`goimports` on every touched file. Formatting is not a debate.
- Names: `MixedCaps`, no underscores; package names are lowercase single words. Drop stutter through package qualification — `bufio.Reader`, `ring.New`, `once.Do`, not `DoOrWaitUntilDone`. A good doc comment beats a long name.
- Getters drop the Get: `obj.Owner()`, `obj.SetOwner(user)`. One-method interfaces take `-er` (`Reader`, `Writer`, `Formatter`). Canonical names keep canonical signatures: `String`, not `ToString`; `Read`/`Write`/`Close` mean exactly what the stdlib means by them.
- Doc comments: full sentences, first sentence begins with the declared name, on every exported symbol. Elsewhere, comment why, not what.
- Guard clauses: `if err := f(); err != nil { return ... }`. A branch that returns needs no `else`. `for` (with `range`) is the only loop; `switch` needs no `break`; a type switch handles heterogeneous alternatives.
- One expression per line in complex conditions, named for what it means — the debugger shows each value, the reader reads the intent:

```go
if contact == nil {
    return ErrNoContact
}
contactIsInactive := !contact.IsActive()
contactIsKnown := contact.InGroup(Family) || contact.InGroup(Friends)
if contactIsInactive && contactIsKnown {
    return ErrUnreachable
}
```

- `defer` immediately after successful acquisition: `defer f.Close()`, `defer mu.Unlock()`. Recover only at the top of a request or goroutine, logging before exiting.
- Multiple return values, error last; wrap as you return: `fmt.Errorf("parse config %s: %w", path, err)` — the message names its origin and stays inspectable with `errors.Is`/`errors.As`. Error strings are lowercase, no trailing punctuation.
- `panic` only for impossible states and init failures the process cannot survive; everything a caller could handle is an error.
- Pointer receiver when the method mutates, the type is large, or other methods of the type already use pointers — one receiver style per type.
- `make` for slices, maps, and channels; composite literals spell field names.

## Concurrency

- Share memory by communicating: channels when ownership of data moves, a mutex when state is genuinely shared. Prefer the simple models — stateless request handlers, independent job queues, optimistic concurrency.
- Every goroutine has an owner and an exit. Know who starts it, who stops it, and how (context cancellation, done channel). A goroutine that outlives its purpose is a leak (see Effective Go's leaky buffer).
- `context.Context` rides as the first parameter wherever cancellation, deadlines, or request values cross a boundary.
