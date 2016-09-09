...

====
 * release manager role that needs to know, at all times, if master is suitable for release or not. 
   (distinct from developer merging onto master  / approver of pull request being the person
    deciding if the change is suitable for release)

 * allows master to drift into state where it is not suitable for release - expecting unreleasable 
stuff to be merged to master.

 * so you're merging unreleasable stuff to master as an official practice.

 * when you have an emergency bugix, master is not in a releaseable state so you cannot release
   that feature because you are blocked on the fact that master is broken.


