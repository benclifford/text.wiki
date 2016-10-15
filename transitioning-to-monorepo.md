Notes on an actual migration from many separate repos towards monorepo

(uber-before)
totally ad-hoc deployment/source code management

before
======

3 python repos, a build tooling repo, about 10 Haskell repos (some forks)

Haskell repos tied together with stack.yaml hard commit IDs into the two
"main" projects with 4 stack.yamls in use.

Python repos not tied together - we just try to keep the latest head of
all three building enough for our production service to work out of it.

Problems:

* sides

* operations side

Step 1:
prototype in separate repo and get basically working in CI

Step 2:
python + build tooling
some devs had existing terrible branches on one of the
projects - they can work
on those separately using new repo for dependencies - 
they're no worse off than before.

python devs seem a bit awakened to the idea that "things can be done
to make their processes better" on the practical rather
than theoretical scale.

