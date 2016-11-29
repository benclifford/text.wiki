a few ways:

* submodules
submodule-like things (eg stack commits)

ugh

* subtrees

preserves actual commits so graph operations still work. git log doesn't work so well on directories because it can't follow the move that happened.


* filter-branch history rewriting

new commit ids, so can't do merges or other graph operations with an un-rewritten tree.
