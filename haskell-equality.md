haskell equality talk/blog post/presentation notes
or perhaps "relations and equality"

I'll talk around and about "==": how do you expect
it behave? where does it misbehave? what happens
when it misbehaves? over some fairly familar structures
such as floating point numbers, unicode strings,
lists and sets.

present this in a live-ghci style - left hand window
is ghci, right hand window is (easy to reload) file of
definitions that we want to preserve; laptop screen is
either those or my notes. (keybindings to change
laptop screen between projector and notes, without
taking projector stuff off projector)

talk about equality
/ equivalence relations as taught in a 1st year discrete
maths course, but with hands on haskell examples, and
in the language of haskell.


think equality usually think `==`

`==` is just a function - it might not terminate.
for example, `[1..] == [1..]`
even though the reflexive law lets us say true
on paper. even if we say
  `let x = [1..] in x == x`
it still doesn't terminate. That's also relevant if
you want to represent numbers as possibly infinite
sequences of values (eg real numbers)

`Eq` / `==` not always defined. Different way we
can do soemthing equality like is if we have access
to datatype constructors: we can pattern match
in a case against the constructores. That is different
than `==` equality. - structural equality. it also
reveals information to the type checker that ==
(or other predicate functions) do not - used in GADTs

`==` is a *relation* - for this purpose, a function
a -> a -> Bool  -- `True` if lhs and rhs are `related`
`False` if not. No specific meaning of what being
related means.

`Eq` (should be) transitive, reflexive, symmetric

reflexivity - most subtle of the three. need for
things like `lookup`, caches - demonstrate broken
cache implementation.

`deriving Eq` gives structural equality. but
manual definitions might not. (define structural
equality -- esp. consider Set as "Set [x]" where
multiple representations exist: [1,2] vs [2,1])

n.b. set behaviour more commonly encountered as (eg)
map keys (where they are unordered and unique) rather
than as a Set type themselves.

implement `seqEquals` without Ord constraint so as
to not cheat (but comment that real set requires that
for efficiency)


floats:

nan /= nan (not structural)

sometimes to deal with rounding we make an "is almost"
relation - it isn't transitive though - can prove
x == y for any two x,y if we assume it is (by baby-stepping)
from x to y. -- this isn't a "floating point" "problem", it's
dealing with the fact that computations aren't "exact". with
infinite precision maybe sometimes you'd still have this
problem.

different "is almost" rule that *is* equivalence relation
(and so transitive) - round to 2 d.p. and compare rounded
figure. (eg round money to nearest currency unit) - but
1.999998 is no longer `almost` 2.000001.
Simple demo: show that 2 + 2 = 5 (two numbers 'two' == 2,
(but actually 2.3 (?) so that they get within 0.5 of 2 so
are == 2, and when we add them, the result, 4.6, is within
0.5 of 5, so == 5)  (hide the 2.3 in a variable called `two`
so we can test `two + two == 5`
)

another property commonly assumed: substitution:
x == y => f x == f y
(again this is a subtle one...)

floating point example: 
-0 == 0, but 1/(-0) /-= 1/0

unicode example might be normalised string equality, but
byte representation length

more general notion of equivalence relations to deal with
different notions of equality and sameness - note `groupBy`
and related functions which take a different equivalence
relation rather than using `==`. That relation still has
to behave correctly for things to make sense.

unicode strings: normalisation to a form and then use
someone elses equality (byte string equality) to determine
more abstract equality. probs can stick a nice
diagram in there...


`>`, `isPrefixOf` are examples of relations that are
not equalities (and are (partial) orders?)


`== :: () -> () -> Bool` you might think could be defined as constantly
true, but that ignores the presence of bottom. We need to force both
sides to succeed , by pattern matching

() == () = True

rather than

_ == _ = True


newtype wrappers to change Eq definition
- so we can pick which equivalence relation to use



http://reedbeta.com/blog/programmers-intro-to-unicode/ has:
"For example, the Vietnamese letter “ệ” can be expressed in five different ways:"
(which should be able to be compared in normal form)
 - internationalised text library has an `original` function which
   wont' obey (I think) substitution on this. check and use as
   example if so.

we have to "compute" equality when using ==, and that computaiton might
not terminate.


reddit discussion:
https://www.reddit.com/r/haskell/comments/1njlqr/laws_for_the_eq_class/


StablePtr: this will let us, perhaps, see that sometimes [1..] == [1..]
but not always. also, this lets us know that x,y  are the same
object; but if x,y have an equality that doesnt' have reflexivity,
we don't end up with *x == *y => x == y  (like backwards substitution...)
-- also see StableName, which is "the same" as far as this talk is concerned. maybe better presented with StableName.
The implication is that &x == &x => x and y are the same object, which doesn't imply x == y because of lack of reflexivity. (but with reflexivity, it does).
reallyUnsafePtrEquality# :: a -> a -> Int# is a fun similarly named thing. (but reallyUnsafe...)

look at all the instances we get in `base` ! (hyperlink for later...)


https://courses.csail.mit.edu/6.042/spring17/mcs.pdf s4.4 talks about "Binary Relations" - points out they are a generalisation of functions on sets.  a ~ b = (f a == b)

 also, a -> a -> Bool is not the only way we might interact with relations (c.f. SQL style `SELECT * WHERE f(a,b)` on a two column SQL relation - that's a binary relation too!)

as an alternative to "newtype"-ing stuff, can define different
equivalence relations, such as `setEquals` on regular lists, which
might be easier to present to people interactively: easier to
define variants, without needing boiler plate newtype wrapping.
although we need the newtype wrapping if we want to demonstrate
breakage of eg maps using newtyped == - so maybe introduce stuff
using named equivalence relations and can then newtype stuff
only when needed.

"is A the same as B?" -- if the answer is "it depends", then equivalence relations are capturing that "it depends"


quicksort (one step) with a manually typed out pivot seems a good
transitivity example, using > not ==  with list [2,6,10,4,8]
any element in LHS [2,4,6] is less than every element in
RHS [8,10] with pivot 7 ... 
2 < 7,  and 7 < 10 -- but how does that tell us that 2 < 10?
because < is transitive.

