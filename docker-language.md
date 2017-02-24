
Extensions that I'd like to dockerfile-like language that
address weaknesses that I've worked around a bit on previous
projects

(based in part on experience in production)

* ability to add subdirs without sending entire pwd as context:

  use: monorepo, want to add subdirs A/ and B/ into image
  but dont care about C/, D/ .. Z/ and those latter ones are
  very large so expensive and wasteful to ship to docker
  daemon only to be ignored.

current workaround: in haskell, build image with A/ pwd,
 then build another image with B/ pwd, chained on from
 first build with dynamic image ID


* cache invalidation

workarounds: explicit token in ENV / ADD a force file

what have I scoped rebuilds around previously?

* local tags / local naming

- scoped eg to local tree


* shared filesystem at build

- for local caches. argument against is weak when build also
allows access to the internet which is totally
non-deterministic.

workaround: run those commands as a docker run / docker image snapshot

