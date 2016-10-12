I like developers/tests being able to build and run stuff on their own machines as close to production as possible.

Corollary: no using advanced features in CI systems that don't easily translate into something you can type at the command line. (eg circleCI multistep definitions in a .yaml file - that isn't executable locally - to run locally I need a translation of that YAML file into a shell script which probably doesn't happen automatically and so probably gets out of sync - the tradeoff is losing eg circleci's pretty segmented presentation of different build steps)

(I have a dislike of hosted CI in general for anything non trivial, which pretty much lines up with if you're building any non-trivial project you'll end up with a bunch of custom tooling)
