My opinions on git usage policy in a team of 8 technical people.

None of this is particularly novel but trying to consolidate
my ideas in one place:

master branch. master branch must always work and be ready
for release. If you feel the urge to say "i committed to
master but I'm not really sure we should do a release yet"
then you shouldn't be committing to master branch.

There are operational considerations then about *when*
you should commit (or rather merge) to master: i.e. not
right before all the people who know how to fix things
stop working for the weekend.

feature branches: do all things on branches; one thing
= one branch; avoid "my development branch"; avoid
long lived branches that diverget from master, but
if you have to, merge master into your branches regularly
if they are long lived (don't squash merge though because
you need that merge history. for example, approximately
one branch = one github issue.

squash merges to master: assume your dev branch has
ugly history that the future does not need to see
and/or will confuse the future (for example, when
I'm trying to go back and find a bug, I don't
care about the syntax errors you committed then
fixed). If you are intending to merge without
squashing, then you are not "working on a branch",
you are working on (the future history of) master,
and you need to make your commits at that level
of quality.


don't rely on being able to rollback. yes some
commits can be. but others can't - for example
database schema changes. (deployment is an
accumulator: you can add to it, but you can't
necessarily subtract from it to get back to
where you were before; distinct from being
able to do that to the codebase)

don't be committing directly to master - if you
committed to master, that means you almost
definitely haven't tested your commit in CI.

CI on all branches - make the results visible,
make it hard to accidentally commit bad-CI
stuff, put a lot of effort into making CI work
(because I've seen situations where organisations
CI was so flakey that it was commonplace to
encounter master breakages along with "oh yes
I saw CI was broken when I merged this but I
assumed it was flakey CI"

do not have release branches where you prepare
a release - this conflicts with the idea of
having a master that is always releasable.


stuff that I'd like that we (the project
that I'm writing this about) haven't done/
are experimenting with:

* monorepo vs many separate repos - make
the version control granularity align
with the release/integration granularity.

* code review before merges
(using PRs and having another
person seriously look over what you've done
and understand what you've done
and not be afraid to comment on it); 
if there's stuff that isn't understandable
to at least one other person, there's
possibly something wrong there.

stuff I've used elsewhere:

* you cannot merge to master unless the
actual exact git tree that you are merging
has already been through CI:

that means you
need to have merged master into your branch
and had it test OK.

also meant we could skip CI on merge to master
because we already had the build, prepared
ahead of time.

* passing CI was enforced by tooling - in
a github environment, imagine that the
merge button didn't become enabled unless
there was a valid CI pass.
