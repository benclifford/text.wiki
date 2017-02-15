functional/dataflow view of tests.

source -> deployable artefact (docker image, dpkg file) is a bit like a function.

source includes actual source files, but also dependencies.

so when a dependency changes, our deployable artefact might change, and so we need to recompute it.
If source file A or source file B has changed, re-run build to generate result C. Failing if something doesn't work. [1]

I wanted to make tests look more like this.

how to know that an integration test between two artefacts A,B needs to be re-run?

if A has changed, or B has changed, we want to re-run integration test and fail if something doesn't work [2]


[1] and [2] have similar phrasing.

A,B integration test can generate a test "certificate" or "witness". We don't care so much what is in the witness/certificate (it could be empty, even) - what we care about is that we were successfully able to build such a witness.

That certificate depends on A, B, just like build artefact C depends on sources A,B.

And so the build system can now tell when to rerun the tests: if we require a test witness, then if A or B have changed, we need to re-integration-test them. And this fits in with the same logic that decides if A,B need rebuilding because their source files S_a or S_b have changed, and so on.

===

untested idea: what goes in the file possibly does matter if we can do something like `writeIfChanged` - say you're integration testing artefact A and B, so tests will re-run if A changes or if B changes, but only want to run a further action (eg redeploy) of B if B changes and has been tested. Make the overall 'all B tests' file contain the artefact ID of B. if A changes, 'all B tests' will run (as desired). there will already be an 'all B tests' certificate on disk from previous build. when 'all B tests' passes, it won't write out a new artefact ID. (so will end up being *older* than the 'A,B integration test' certificate, but that's how `writeIfChanged` works...

witness files can also be used to know if a workspace has been prepared, or if an artefact has been deployed (the latter being why I want the above `writeIfChanged` behaviour of final test -- so that a redeploy witness can depend on an 'all B tests' artefact.h