My cache is better than your cache
==================================

I've noticed a repeated antipattern of
build tools which maintain their own
caches, and ask you to trust that they
can do their caching correctly; but don't
interoperate/trust the caching of lower
level build tools.

For example, nix and docker both don't
interoperate with stack's .stack-work
cache: they want to build from scratch,
rather than re-using those caches; but
then ask you to trust *their* cache
and don't rebuild when asked to do a
rebuild.

Or... i'm going to download a binary
replacement for a local build, and then
discover that all I needed it for was to
upload to a docker image registry... but
the image registry already has the image
we want. so we didn't need to do that
download...

