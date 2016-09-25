don't separate "build tools" from "build sourcecode/projects" so much.

in the same way that moving source code into a mono repo can be easier to manage atomically, i am building eg dockerfiles from that same source tree and building them as part of the build process just like any other component.
(ick slow when you change the dockerfile for one of the base images which needs a few hours of tooling recompilation: problems there are lack of our use of DAG-style packaging for a couple of expensive dependencies. but if you were going to not bothing rebuilding, you wouldn't be confident that your test was right)

caching outside of `pwd`... stack and docker both cache things outside of build workspace and can sometimes detect if you give them the same input and not have to recreate the output. make use of this with shake's writeFileIfChanged so that if a dependency re-runs it doesn't necessarily cause downstreams to rebuild. (don't have a full handle on when this does/doesn't happen)

"sharing" and selective rebuild from current workdir is a special case of "we have some artifacts, that might be out of date; and we want this end artifact" - that happens to work well because the nature of what is being changed is fairly incremental within one workdir.

can also look at making file-based artefacts for docker images (at moment, output is docker image ID, which might not always be valid - and I haven't figured out if I can do a validation of that image ID to ask "does this image ID still exist? if not we need to build again or import it from somewhere). and sometimes introduce our own stronger notion of not caching (eg using separate ~/.stack directories based on LTS version for ghcjs...) or because docker's apt-get caching is a bit fuzzy

creating a new workspace (eg in CI whenever there is a new branch in our CI) - can I prepopulate a cache of artefacts so that we don't have to build everything again? stack does this by having a global cache, so maybe if I can coherently make docker do that too, that would work there... shake has scope for changing dependencies and things based on what happens during a build... maybe that's useful?

don't want to fight existing tools cache mechanisms or package build systems - we have docker, stack, pip, apt, make in use. to some extent, I want to know when I need to give those tools their chance to do their work, and I want to know if they actually made any changes when they ran.

slight conflict: choosing what to (re)build based on what we have sitting in workdir already and file timestamps being changed (or file contents changing, as an option in shake).
but different view is we want a more strict function from input files to output files, ignoring what's in workdir - that can be cached more globally, rather than just in workdir. stack does that. docker maybe can if we give it the right kind of inputs? (eg no symbolic labels)
