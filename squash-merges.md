# squash merges vs non-squash merges

Various schools on how to merge development branches into master.

Github's web UI traditionally supported only regular merge on pull requests. Now has squash merge too.

Squash merge loses the history on the development branch, and replaces it with a single commit.
Mainly I think the argument one was or the other is: do you want to see that history in the longer term? What is that history?

On most projects I've worked on, what lives on the development branch is a load of crap, with "whoops, try again" style commits.
