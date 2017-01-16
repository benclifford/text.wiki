for example, docker files that install compiler (or more abstractly, a machine readable description of the dependencies)

makes changing those tools on a branch very easy (compared to having to separately add in new versions and try to make it work with both before/after changes)

maybe for a "pure" developer this isn't so much of an issue, but it is great from the perspective of someone who maintains the tooling environment - you can remotely change the software on your developers workstations and in CI at the point that they need it (i.e. when they're on a branch that needs different software)

this is basically a for-monorepo argument.