Not sure if this has been written in this form.
Not sure if *associativity* is the right term.

In maths: associativity:
a + (b + c) = (a + b) + c

As long as we keep the order of things, it doesn't matter how we group the operations. We should get the same result.

Working with git master, we have a bunch of commits (actually not linear, because of merging). For example: A -> B -> C -> D -> E

We can deploy(*) E. But more likely we deployed A, then deployed a later version C, and then deployed a later version E. We would like what we have at the end to be the same, either way. (that's what I'm using the term associativity for).

* deploy means at least: run through cached build system; deploy with database migrations.

bad dependency checking/cache invalidation (the famous CS problem)

fiddling with database migrations - something to do with storing diffs in version control, rather than storing the levels and letting deployment compute the diffs from version control. (which is hard because migrations can do more than adjusting schema)
