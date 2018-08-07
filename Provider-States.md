There are several states a `Provider` can be in:

- `Unregistered`: When an address `P` hasn't successfully called the `bond()` function, or when it has and then resigned with `unbond()`
- `Registered`: When an address `P` has successfully called the `bond()` function. Being in this state means that:
    - `P`'s provider parameters are registered in the `registeredProviders` mapping
    - `P` is in the [Provider Pool](Provider-Pool)
- `Active`: When a `Registered` Provider `P` is in the top `numberOfProviders` in the [Provider Pool](Provider-Pool) (which is ranked by total amount bonded to providers), `P` becomes `Active` when someone calls the `initializeRound()` function. Being in this state means that:
    - `P`'s provider parameters are copied to the `activeProviders` mapping
    - `P` is available for [Job Assignement](Job-Assignement)
- `Unavailable`: When an `Active` Provider has too much on his plate and cannot accept more jobs, he may signal his unavailability to the network and enter the temporary `Unavailable`. TODO: Define behavior for selecting next round's active providers