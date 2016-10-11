something about composability:

two dags we can "put together" and they might join on their dependencies.

but `make` doesn't allow expression of the right kind of dependencies - eg if we don't know what the output
file will be - so we have stuff that has to run every time. and maybe we have variable assignemnts at the start
which rely on a setup target having been run.

`make a ; make b` doesn't necessarily equal `make a b`. It might produce the same results but might duplicate a large amount of work because we can't properly track if the work has been done (/ is up to date).
so `make a ; make b` should produce the same artefacts as `make a b`, and it should cost approximately the same.
**

'a' might be a phony target, for example, because the artefact we want can't be expressed as a single filename.

in mixed ghc/ghcjs projects packaged as .deb packages, the .deb generation (with a timestamp filename) has to happen every time, and the compression of ghcjs output code has to happen every time.

shake style dependencies are a bit more composable in the sense of criteria ** above.

this is also a thing to think about as a desirable property when writing rules - what happens if I run some subset R of these rules, and compare the results to multiple invocations where each invocation has some random subset of R? (not necessarily a partition - some could overlap) - especially with procedural/phony targets...