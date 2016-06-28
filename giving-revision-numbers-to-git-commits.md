svn has this. hg sort-of has this - but different between users/repo. (cvs doesn't)

want a number that goes up when you commit stuff.

count the number of commits in the history of the current commit.

as long as you only advance by adding descendant commits, such as from merges, rather than force-pushing to a different line of history, this number will always go up. not necessarily by 1 each time.

doesn't say anything particularly meaningful about comparing versions between lines of history (where one commit is not an ancestor of the other)

