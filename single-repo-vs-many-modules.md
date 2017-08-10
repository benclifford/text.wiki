see also: [git-within-git.md](git-within-git.md)

for relatively small scale apps (small in deployment complexity rather than eg compute/data size)
for various forms of linking between modules: compile time API / JSON-over-http API

git submodules quite awkward to work with. initial feeling is that it'll give mono-repo feeling, but not really.

are your modules going to be used by anything other than main application? if not, then don't version control separately.

if you're having to synchronously re-deploy two components because theres a version incompatibility, that might be better handled by being in one repo.

code review of patches hard with submodules - you see a commit ID change, not the actual changes. So similar risks to copying a file from outside of version control into version control.

same commentary applies to other tooling which embeds commit IDs - for example `stack` lets you put explicit versions of modules in, by giving a git repo ID and a commit ID in `stack.yaml`. This has basically the same problems as submodules.
