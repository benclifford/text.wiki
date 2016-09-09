...

====
 * release manager role that needs to know, at all times, if master is suitable for release or not. 
   (distinct from developer merging onto master  / approver of pull request being the person
    deciding if the change is suitable for release) - and prepare-release/release occasionally workflow needs to happen (and remember you can't just fork-release master because it isn't suitable for release)

 * allows master to drift into state where it is not suitable for release - expecting unreleasable 
stuff to be merged to master. if it isn't ready to release, don't put it on master. (that's one of the things i really like about continuous deployment - it's a very harsh way of asking "are you telling the truth?" when someone says a thing is ready for release. or "when i meant it was ready for merge, i didn't mean it was ready to go live" (so what did you mean?)

 * so you're merging unreleasable stuff to master as an official practice.

 * when you have an emergency bugix, master is not in a releaseable state so you cannot release
   that feature because you are blocked on the fact that master is broken. or you now have to branch off a separate release branch and  put in extra effort to bugfix on both branches. as the branches diverge this becomes harder.




