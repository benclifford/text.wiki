(but also an accumulation of thoughts from previous projects)

transitioning from "scripts" to "applications" (traditionally i've seen people talk about scripting vs programming languages - but "production quality" applications is a better description for the RHS, i think, not "programming")

exception handling: throw eagerly. catch rarely. your (library-like) code will rarely be in a position to know what the right thing to do with an error is, so all you can do is propagate it - for example, are you being used inside a command line tool, a periodic unattended task, a user-facing HTTP request?

code review: do it, even if it is only gently. increases the culture of a communal code base rather than "his code / her code". github has recently got some OK stuff to get started with this - eg pull requests. culturally it needs to be ok to reject/question stuff rather than a token "I briefly looked at this, and looks good to me". awkward in a small team working on different things to find someone to review, but that will present awkwardnesses elsewhere too such as when the committer leaves.

issues not meetings - especially in distributed timezone team. especially because your team probably doesn't have anyone qualified to chair a meeting.

binding applications distributed over place or language: json API is ok for this at low volume. distinct from using JSON as an internal calling convention within one specific version of an app (eg compiled from exactly the same codebase, and not intended for one piece to change version separate from another)

boo to pinning actively developed code by commit ID (submodules, or stack commit IDs). it's ok-ish for rarely changed external code but still icky. get this stuff in a monorepo. (unless you're genuinely intending to feed changes back out)

even when your production app is a single site/service, there are still multiple installs of it: in build/deploy system, in testing environments, in developer environments. not architecting with that in mind causes awkwardness - awkward to install, awkward to safely run,  global logging system turns out that it shouldn't be so global after all, likewise credentials that can lose you money or reputation (eg AWS keys)

programming style is possibly more important than programming language: i've seen ok stuff in PHP and bad stuff in Haskell. dangerous haskell slide of "it compiles so it must work"

test state that will persist across version changes, not just the new version with all clean shiny state: database migrations, job queues, secret schemas (eg json or other encodings) hiding in your database

database subsetting tools to help test against cut down version of real database are weak. wrote own but it's not open sourced.

more mathematical theory (that sounds pretentious) of graphs of versions of data formats and how migrations can be applied. difficult to apply migrations in a fixed order in the presence of eg version control merges.

cache management takes up a huge amount of time, if you let that be a very wide definition: package caching, ad-hoc implementations within applications, docker, build systems not realising an object file needs rebuilding. really need a manual "destroy all the cache" button to work around those bugs.

monorepos are nice (see other comment about commit-id based sharing of code). having moved from many repos to two, dealing with cross-repo changes is jarring.

keep as much description of build environment/tooling in version control (in executable form, such as scripts) as possible - this allows it to change along with the code that needs to change, and allows changes that would break old build by letting it happen at exactly the same time as that breaking change.

realisation how little some programmers know about ops and about systems

complete container isolation is generally not what is needed in almost everything i've done. poor design/handling of how that isolation should not happen is frustrating.

containerisation for different software stacks is something I find very powerful.

NFS/workstation model from decades ago is a nice way to reason about separating container stuff - shared homedir, a few shared global dirs, nothing else shared, if something is shared then it should be at the same path in all hosts/containers.

squash merges are nice for removing irrelevant developer history

you'll end up with custom tooling of some kind. accept it.

filesystem mounts as as much an API as any other API

minimise the different channels of communication - eg slack and github issues (although I'm not particularly wedded to those), with slack for "non-binding" stuff

people leaving with knowledge only in their heads is expensive and hard, and asking them to brain dump on their last day is a terrible thing to do.

everything that might need rebuilding/regenerating should be being automatically rebuilt as a matter of course. if it isn't being tested automatically, it's broken.

with few users, dev infrastructure is bigger and more important than production infrastructure.

repeated build/test even though "nothing has changed" can help find things that have changed (eg external URLs going stale after 6 months)

holy shit it's hard to get people to submit coherent bug reports that aren't "IT WORKED YESTERDAY AND NOTHING HAS CHANGED"

sad that a bunch of useful incidental tools will disappear off radar as they're not open source licensed

i have no real feel for how to do schema versioning for ad-hoc-schema stuff: JSON-in-SQL, AMQP messages in flight at upgrade, AMQP queue definitions

Silent discards of bad data rather than (eg) an exception are so so tempting. this also means code paths that don't have a final default case/ chain of if statements that don't have an "impossible" `else` at the end, so code runs without any case matching. Printing a message to console counts as a silent discard because you don't know if anyone is watching the console.

"Printing to console and succeeding" also applies to "warnings" from compilers and other build tools -- case in point is stack/cabal pointing out a file is missing from some dependency list, and that it found it automatically and built succcessfully. that's fine, but it means it won't perform a rebuild if that file changes (because it isn't in the dependency list), and that will lead to weird cache/rebuild problems one day that will be solved by a mysterious "clear build cache" click. that should have been an error, at least for committing to trunk, not a warning. - maybe from the mindset that build/packaging is a second class citizen?

I like being a tool builder for local developers/users - there is an incredibly fast turn around and very high user interactivity (seconds rather than weeks) compared with external users who are using the end product, and I have a much better understanding of their problem domain than I do with external users.

it's sad when that tooling isn't open sourced and so gets consigned to history when you leave.

code review is made harder by you making irrelevant tidyups. much harder if you have a tool (like an editor) that is making irrelevant tidyups automatically. make the tidyups in a tidyup commit.

working 9-5 is ridiculous waste of my time, and bad for my health (less exercise, less social interactivity, worse diet - less time to cook)

people are so so bad at documenting APIs: both in written form and in "here's a sandbox that behaves 'exactly the same'" that doesn't.

it's hard to justify (even to self) to put a lot of effort into rewriting/rearranging code that barely works ok already.

if you aren't rebuilding/redeploying stuff very regularly it rots rapidly, even though "nothing changed".

people don't like having their servers rebooted. even if it is to see if the servers will reboot successfully. misplaced desire for uptime that will result in less uptime in the long term.

i really like being able to install new software on developer workstations and CI, through version controlled container descriptions. i really like being able to have those descriptions branched with the rest of the software (in monorepo) and have build tool manage that (so you don't have to build an environment distinct from building the software)

SQL databases are great. Whatever your complaint about them, it is likely to manifest in a different way with whatever you use instead.

lots of my job seems to alternative between "developer mode" and "support mode" - lots of writing about developer-mode stuff (for example, the "maker schedule") but i see a lot less about support mode, where I'm providing additional knowledge on demand for someone else who is maybe on maker schedule. Lots of rapid paging in and out of other peoples projects. -- it's extremely hard to make decent progress on a project that needs a couple of days intense concentration when interrupts are happening like that, and leads to sitting round apparently just fiddling, waiting for the next interruption (although that time can be valuably used for small things like minor code tidyups)

there's some set of tooling that thinks it is cool to output ansi control codes to change colours in output even when you're logging to a file - i don't really remember that happening a long time ago (maybe because the only things that used to do it were interactive apps that you'd not run directed to a log?)

if you are putting a cache in your build tool, please make a button that deletes the cache that can be pushed by the user. no matter how correct you think you are in your cache implementation.

there's more of a gradual change between "your code compiled" and "the tools needed for your code to build on" than a binary (false dichotomy) "pre-reqs" / "not pre-reqs" separation: at one end things like stable gcc-style compilers that don't change / don't need to change much, at the other end your code, but in the middle things like library stacks that change every few weeks and are specified as part of "your code" (eg in *.cabal or requirements.txt). having everything from very low down in the stack controlled by one build system makes managing this easier.

while docker is cool for making images, I think there is value in more traditional packaging tools on top of that - for example, docker images are "linear" and doing naive build X, build Y, build Z incurs additional rebuild expense if (for example) Y doesn't depend on X, but X is changed/rebuilt causing Y to rebuild. (on the plus side, just being able to stick whatever wacky sequence of unix install comands someone came up with for their project is great - for BYOD developer machines, and for testing branches in CI especially? )

single signon usually feels worth the effort if your userbase already has the right accounts (eg github for developers, a google apps domain account for most staff)

why do I always get suckered into looking after systems? (i know why)

stopping devs from throwing stuff over the wall: this doesn't have to be a hostile exercise. 

dockers garbage collection story sucks

on this project more than any other, i've been in a "patch the sourcecode of some piece of your stack" mode more than in previous ones. I haven't done it a huge amount, but more than previously. Having infrastructure in place to support that (buildosaurus/docker/stack) has been useful. having it incredibly easy to take exactly the version you have now and patch one line without having to do a port to a different version (i.e. I can grab the source, make no changes, and have the same environment that I have now)

avoid using docker image tags - namespace scoping is wrong for a lot of what I do (branching, multiuser)

`docker build` not allowing filesystem mounts for build caches is frustrating, especially when the build process is attached to the biggest cesspool of unversioned/uncontrolled state in the world: the internet. I've worked around this by avoiding `docker build` and `Dockerfile`

what a lot of dependency wrangling. and of dependency-liveness-laundering between at least 4 different build tools (stack, 2x shake, Make)

build system term: convergence -- does anyone else use this? (in the sense of if I run `make` a large number of times it eventually stops rebuilding things)

build system "[witness certificates](test-witnesses-certificates)" - I only really thought about this recently, but they can be done even in `make`. Not sure why I haven't come across the idea before.

making shell quoting work right, especially in the presence of things like `docker run` or `ssh` or `sudo` which are running a piece of command in different environments. UGH.

understanding who and where to report errors (and warnings) isn't well understood by our team - you're firing out errors like nobodies business and each one of these could be waking someone up in the night to fix it, when in fact there's no actual (higher level) error at all - eg it's some service is restarting for a bit. there's an Old New Thing about putting things in the notification bar that is a bit relevant, and some stuff I read ages ago from Google.

having a decent desk/chair is good. also, a full size keyboard - omg all the keys.

terrible is the temptation to "just manually edit your supposedly-automatically-configured" environment. if it isn't automatically healed right away to force proper use of the config system, it'll come back to bite you later.

keeping your secrets in version control is not only a security problem, but also an architectural one in so much as you possibly haven't really been thinking about how this stuff will work when deployed elsewhere (which it will be, like it or not) - it's the "one deployment" fallacy(?)

`error "haha"` still fills me with rage

always run bash scripts as `set -e`. (ties in with other notes about exception handling and not just logging errors)

postgres is amazing - I am even more convinced than before that you almost definitely should not be using a non-mature non-sql approach.

I quite like jenkins as a glorified cron with a UI, when the cron jobs are exposed to informal non-systems people

jury is still out on template haskell (vs other ways to declare haskell-compatible code)

even facebook can't make API sandboxes that are acceptable to me (i.e
behave sufficiently like the real thing to make me confident in
using them) - this makes automated testing of stuff harder (eg we test
against live API which can leave test detritus in the production account
and risks spending real money)

"let's put this into production and see what breaks" is
horrible - partly a symptom of having insufficient component tests
that can run separately from the production system. (eg in one case,
unable to test that some json->data structure deserialisation worked
except when it was parsed by a production cron job...)

runtime environments that don't have some kind of context stack
trace suck. (not necessarily a "stack trace" in the traditional
sense of the word - because eg might be lazy functional stuff,
or there might be other context that isn't conveyed by
source code line numbers, like parameters...) - see NDCs in
Java
  -- for example, where does this error happen?
 `could not parse Facebook's response as a JSON value (when expecting a Int, encountered String instead)`
  -- deep inside some nested JSON... but where?

what's the best way to test against external APIs? cron scheduled
runs of master test, where a successful test now doesn't
inhibit a successful test next time? (eg. fb/instagram have both changed their APIs when we weren't expecting it, and features are naturally deprecated and switched off over time)

easy access to source code of entire stack is pretty compelling to me - "if only I could add/fix a debug statement at this deep point in the stack". mechanisms in place to allow you to do that, rather than compel a long build. understand how to check out a git repo of the same version that you were using in some other distribution and how to get it in stack in place of automatic one. that will be different depending on the particular packaging check. in haskell "wrap and rethrow" combinators seem nice? (not just adding source location which could be done automatically)

docker is good for "ad hoc" install of code using whatever build/install mechanism you want; at the cost of that build being less reusable in different environments (only as a root for another docker build in linear fashion) - compared to apt or wheels which can be "build" and then "installed" quickly in more arbitrary combinations.

gradual typing - did this with mypy on a python codebase. was perhaps more interesting in getting the devs to think about types and architect their software that way, rather than actually getting typechecking working (which was a slow and partial process)

transactions vs connection sharing (esp. multithreading) - non-composability that surprised me and seemed to need some explaining and reasoning, although it seems obvious in hindsight and I'm not sure why I didn't know this as a fact already

three(?) different ways of merging stuff into a monorepo, each with upsides and downsides.

office LANs where you can't get to your workstation easily from elsewhere on the internet are ridiculous (that doesn't mean you shouldn't have a firewall...) and a big impediment to me being able to move between (eg) home and office and keep working

office LANs that don't provide ethernet to each desk but expect you to use wifi. ugh.

people doing crazy hacking round to make things better(worse) is made worse by them having root access and them accidentally installing weird things you discover a year later.

I have really liked being given API examples as standalone snippets (curl is my favourite, but standalone any-language code blocks are cool too) - here's the interaction and it's small enough to fit on a single command line.

everything-monad (based on IO) is ick. I'd have like to have seen
our particular app (on the server side) look something like these IO-like effects: DB-read, DB-write, getCurrentTime, interacts-with-internet (facebook, instagram, geolocation), logging, throws/catches IO-like exceptions, interacts with persistent local file store. the getCurrentTime effect is probably the one that needs most explanation: if i have a constant DB/environment and know I'm not interacting with the internet, I should get the same behaviour whenever I run a test. except some stuff changes based on day ("count X in the last 30 days") for example. access to current time captures that effect, which is used a lot. there's a nice link somewhere also about why you should just accept that IO exceptions will happen in anything built on IO, and stop trying to wrap them in EitherT style wrappers.

habitual reading of other peoples commits and commenting on them (even as post-PR changes - eg lets see what happened yesterday / while i was on holiday)

multithreading bugs... just don't do multithreading (theano vs rest server - bugs only appeared when we got more http req concurrency I think, for example, and SQL vs transactions - similarly)

after working with haskell `do` notation's explicit sequencing I find myself finding effectful function application syntax looking weird. which I shouldn't do, and so need to spend more time in other languages.

expectation of spending at least a day coming up to basic speed on a component with the help of a developer who knows how to use it/change it - without being overtly productive. if you aren't going to do that, you aren't going to be able to develop that component. and so teams end up being the X people or the Y people or the Z people with very little ability to fix each others code / add features they want but the other people don't prioritise. this is something I felt guilty about doing before hand.

virtualenv, stack: good for living in one little world. awkward for moving out of that world (and move to docker where the one little world is most of an OS image)

failure combinators (in haskell) - similar to "we can run these 5 tasks in parallel", "we can run these 5 tasks, even if the first one fails"
- esp note wrt 'go' boilerplating of error handling

at a particular scale, shared filesystem is a fine API component and database - the semantics are mostly understood, it scales well up to a point, there is lots of tooling for working with it, and libraries too.

provenance of stuff in your caches is important when your cache
is big enough, so that you can do selective invalidation, because
complete invalidation is prohibitively expensive (and maybe
no longer possible if it is 'caching' ephemeral data?)
[eg recompile all debian packages from source... we don't do that
because we trust that the apt repos are suitable caches of the
compiled versions]

evaporating patch-stack (eg using stg) as an alternative to feature branches - I like it but probably not for general developers? "i probably want to make this change as a single commit, separate from my other work, but I'm not sure", or "I don't want to test this single commit fully at the moment - i'm confident enough that it works for my development purposes, though". very bad for sharing code (between devs or between workspaces) though.

picking a build tool (eg stack, or whatever) that fits your current environemtn (eg all haskell) but then when you expand beyond that, your tool is suddenly not as useful: you have to go to a big effort to expand just a tiny bit to accomodate that one file generated with a different tool (but then you are in a situation where it is easier to accomodate other tools) - hence eg move to docker, shake, supporting python, lessc, css munging, purescript - but that has its own (different set) of limits.

leaving really shows how much random fiddling done by a human kept things on path - attempt at 2 weeks of "i won't do anything related to day to day systems poking" didn't work so well... also having one person so on call/needed that they can't disappear for two weeks is a bad sign, both for their health and for general company resilience.

"that thing is too complicated and I don't understand it without N hours of study, but I wrote this replacemnet thing (which although is complicated) I *do* understand (because I spent 3N hours building it), although you don't understand it without N hours of study (and it's buggy and has no other users and an off-the-cuff made up architecture, no documentation, no error handling etc)" - a particular feature of NIH

"please write everything down" rather than "please train your successor" is ick

code gen: like compiling but worse: terrible is the temptation to "just edit the output" a bit and check it into version control. meaning you now have denormalised forms.
