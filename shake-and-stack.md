building a project which uses stack to build haskell components, and then does some non-trivial processing
(of both shake output files and in-repo files) to produce a final application (and then a final .deb for deployment)

would like to use stack's ability to decide what needs rebuilding on the Haskell side, because it mostly does the right thing. but then want to have shake do the rest.

eg 'stack' generates 3 .js files (from ghcjs), which we then postprocess, an expensive operation (minification and compression)

when building, always want stack to run, so that it gets a chance to do its rules. but it might decide to not rebuild eg the .js files (because nothing there has changed). so don't want to re-minify/re-compress those js files.

shake has almost-the-behaviour I want, with the ability to write content to a file but only if the content is different (alwaysRerun/writeFileChanged). but I can't quite see how to do what I want. something with oracles? (which get run every build when they are queried, and can then give an answer... so maybe oracle runs stack and then returns hash of relevant output files?)

could always run stack before running the shake build, but that makes things like a clean target weird: first we build everything, then we clean it.

(part of same build system, but different problem:) how to chain things with variable filenames? eg minified css/js named after the hash of the content. or deb named after the build time.