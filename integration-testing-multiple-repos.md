# Integration Testing Multiple Repos

## Goal

I'm trying to address two related situations here involving one project being
built out of multiple git repositories, all under the control of the same
group of people.

## Motivation

The motivation for this note comes from working on a project with multiple git
repositories, where an "upstream" component regularly changed its API, causing
the compile for a "downstream" component to now fail in CI, despite not having
been changed since its last successful CI build. This led to a lot of finger
pointing and frustration.

I've recently come to work on a couple of other projects which involve
multiple repositories, and this is my attempt to resolve those frustrations.

From a social perspective, the important point is that this requires buy-in
from the owners of every repository involved - a large part of the initial
problem was that "upstream" components didn't seem very invested in
not breaking their "downstream" components builds.

## Techniques

I'm attempting to set up an environment which can be built in a CI test,
with Github Actions being my immediate CI system; and can also be built in
a developers environment with arbitrary changes to arbitrary repos, without
needing to commit and push to a separate build system.

There are two broad stages:

1. Prepare the candidate sources trees all in a row next to each other.

2. Build/test those source trees, with all references to other components
being pointed at those source trees.

## Alternatives

I'm a fan of a small number of large repos (aka monorepos), and my general
feeling is that if a project is so tightly coupled that it needs the
techniques described in this note, then it is likely to be better off inside
a monorepo.
