# Configuration through Python Objects

I work on [Parsl](http://parsl-project.org/), a Python workflow library. In 2016, we switched from a JSON configuration format to configuration using Python objects: [commit](https://github.com/Parsl/parsl/commit/0a2b647300120f730543ef492c34bf81d88f25ef), [issue #133](https://github.com/Parsl/parsl/issues/133)

This file contains some of my opinions on experiences since then. It started as some notes I made while I was wondering about making a submission to [CONFLANG 2021](https://2021.splashcon.org/home/conflang-2021).

## What we had before, and what it turned into

TK examples of json and post-json configs (eg in issue #133)

## As an Embedded Domain Specific Language (EDSL)

If you're into embedded languages, perhaps you could describe this as a shallow embedding (TK link for def of that phrase) and you would recognise most of the rest of this document as describing the advantages and disadvantages of such a shallow embedding. If you don't know what that means, that's fine - you don't need to be an EDSL fanatic to read this page.

## Syntax

Any configuration language has some lexical(?) syntax which (people can bikeshed over plenty](https://wiki.haskell.org/Wadler's_Law).

It's nice to use someone else's syntax which is already well understood: learning a new syntax (for me at least) is a massive stumbling block. (I *still* don't have a proper gut feel for whats going on with YAML, for example, and I remember plenty of confusion trying to understand Haskell/Python significant-indentation when I'd been using C/Java `{}`s for years.)

Initially, our configuration was JSON. Now we use Python syntax. Both of these are somebody else's and both are well understood: you can expect to find someone nearby who can help you with syntax errors, if nothing else.

Python syntax would probably be an unusual choice for a general configuration language. However, our software is a Python library, and so we expect users to already be familiar with Python syntax, or at least interesting in learning it for the purposes of using the library, and we do not expect familiarity with anything else: some of our users would be comfortable with JSON, others come from a FORTRAN tradition.

## Language features that drive expressibility

It is common to write out a Parsl configuration file without using any serious language features. Such configuration files look mostly like a mechanical translation of their JSON form. Some users seem to internalize that style as "this is just a traditional text file configuration format."

Other users internalise this as "my configuration is a Python expression" and so "automatically" make use of Python language features that they already know.

Most commonly I've seen:
* variable use, to break up a large configuration declaration into pieces;
* we use functions quite a lot to provide configuration options: what might be a particular mode keyword in a text file is implemented as a function invoked as part of the configuration (more on the downsides of that later).
* one user used list comprehensions to turn a list of hostnames into a list of per-host executor configuration objects: fancy tech for text file configuration, yawn-level boring for Python.

One downside of this is that some users who have internalised the format as "this is just a text file" then start wondering... what does this "keyword" mean? ... when it's actually a variable defined elsewhere (obvious from the syntax, if you're treating it as Python syntax; but not obvious if you aren't), and what other "keywords" can I put here? ... when it's actually just a function call. (and why does *this* keyword have `()` after it but *that* one doesn't?)

## Langauge features that drive usability

Python has type annotations (yes, really, [PEP-484](https://www.python.org/dev/peps/pep-0484/)) and inline documentation for constructors and functions. Again, these are nothing special for a regular programming language, but we use them as follows:

* We use [typeguard](https://typeguard.readthedocs.io/en/latest/) to type-check many user-supplied arguments in Parsl. Parsl configuration is just invocations of some different Parsl library constructors/functions, and so for both users and developers, type checking happens the same for configuration as for the rest of Parsl. There is also the opportunity for static type checking using [mypy](https://github.com/python/mypy) but I haven't seen this done in practice: my feeling is that mypy would be run right before starting a Parsl workflow, and one of the first things the workflow does is load a configuration; so the distance between static and dynamic checking would be very small - on the order of a few seconds.

* We document Parsl on readthedocs.io in part using automatic generation of API documentation from embedded docstrings ([PEP-257](https://www.python.org/dev/peps/pep-0257/)) and type annotations. Again we are in the habit of doing this for general Parsl API calls and so the habit transfers across to configuration naturally. Docstring-based API documentation seems to have slightly more chance of being kept up-to-date than a separate API document, and that translates to the API-like bits of configuration documentation also being more likely to be up to date.

* At-REPL help is available using `help()` based on docstrings, with the same advantages.

* In Python-aware editors such as vscode with a Python language server, mouse-over popups/autocomplete appear when editing your configuration files, showing relevant documentation. This is the sort of feature that I think we would be extremely unlikely to implement for a JSON-style configuration format, and for me is probably the biggest "interesting thing absolutely for free" feature of using Python configs.

* From the parsl developer perspective, configuration options look like arguments and object properties (because they are). This feels easier to deal with (to me) than having a separate universe of configuration options.

## Conflating construction, configuration and composition

Parsl is made up of a number of components which can be fitted together to suit the needs of a user.

The configuration style that we adopted conflates the configuration, initialisation and composition of these components: a Parsl `Config` object is constructed (in the Python sense) to compose various other components (hierarchically) which must already have been constructed (in the Python sense) in order that they can be passed as parameters to the `Config` constructor.

The program source text defines the configuration for a component, but that configuration never lives in the Python runtime: the only thing constructed in the Python runtime is the component itself.

This has some downsides:

Component construction happens deepest-first, under the control of the Python interpreter. There is no parsl-level context provided to each component at construction time, so each component does not know what it ultimately will be contained in.

This leads to components having a `.start()` method where more initialisation can happen, once the whole configuration hierarchy has been constructed.

It also often means that loggging happens too early - most notably, before parsl's logging initialisation has happened. Nothing in this style allows us to easily force that parsl has had a chance to initialise before configuration construction happens.

There is a bit of a jumble between configuration-like construction (where specification of a parameter is merely copied into some internal property) and initialization-like construction (where the object does things like make network accesses or starts helper processes). The latter means that merely importing a configuration using `import` makes "stuff happen" that can be surprising and unwanted.

This same jumble means that configurations are single-use per python process: the component objects usually aren't expecting to be used in multiple python configurations. Some behaviour that is "initialisation at construction" should really be "initialization at .start()" to fix this. See deepcopy section later.

On the plus side, externally provided plugins fit in very naturally: each layer of configuration expects to be given a properly configured component object for the layer below it. It cares that the component is a Python object implementing the correct interface. It does not care where that Python object comes from or what was necessary to configure it: Python already implements features to support libraries and instantiating classes from those libraries: the `import` keyword is part and parcel of everyday Python programming.

On the whole, then, I don't have a strong opinion on whether this conflation is a good or bad thing.


## Misc notes to sort


* serialisation back out:
    we want to at least log the configuration you're using. can ask each layer to write itself out. python already has __repr__ for TK-machine-readable-ish output (vs __str__) 
    python mixin to help with that - but means we need to cache constructor parameters. this makes sense in "config-like" land but not in "component-like" land. nothing requires that mixin to be used (which is a blessing and a curse: can implement own more intelligent output-  in practice that hasn't happened... and its easy to forget and not notice at review... leaving a more usless __repr__ form of just classname and object id)
    can only write out "fully normalised" output - by this stage we don't get to see the input syntax tree - the other representation of that is the original source code. helper functions/variables disappear.
    eg1: helper functions including things like: "the IP address of the current host" - it would be useful to know that someone used that function rather than wrote a literal IP address, for example, when debugging someones log files) 
    eg2:
            storage_access=[FTPInTaskStaging(), HTTPInTaskStaging(), NoOpFileStaging()], 
   this is actually the default value for storage access, and it might be nice to represent that the user left this to default (in addition to the actual "value" of the default)
   - deepcopy has related issues - see conflation section.
   - this has led to some developer tangles: "of course" you can copy or print out a config, right?

* config file loading
    - python lets you dynamically load and run python code - so you can load a config file based on eg a command line parameter.
    - but those are in some sense "special" (or at least different to normally imported files) and that sometimes causes trouble - eg interacts weirdly with serialisation (which we do lots of, over the network).

* effectful config loading: at present, if you run pytest, it loads a bunch of config files (beacuse it loads *all* .py files to look for tests) and some of those are effectful-on-import - for example, generating network traffic to determine own IP address. (generally bad to write effectful-on-import stuff from a python perspective, but from a config-in-a-config file perspective, just want to write out your config and not do more awkward stuff that we've done) - clash of what is right for python (dont' do stuff just for importing) vs what is right for configuration files (write the config file with as little fluff round it as needed).
  - cannot "re-use" a config because its active componetns not a config. need a whole new python process (perhaps?) and cannot duplicate configs without further support (see other comment(s) on deepcopy)

* embedding other language fragments
   * eg. slurm configuration prefixes
      - show a slurm .submit file with #headers
   * pretty ugly. multiline literals in python are ugly either with \n or """ syntax. although """ looks nicer. but it's doable.

* embedding configs inside other configs, not as files: same python config style works for workflows themselves, which can then embed a workflow 

why this isn't an approach i recommend for everyone: (WHY YOU SHOULDNT DO THIS)
  * principal benefit (to me) is that users are already in pythonbrain, so python is the obvious candidate. especially given our workflow library principle which is write your stuff as an embedded python DSL sort of thing.  If you aren't making sometihng very strongly python oriented, then probably most of these benefits disappear.
  * but maybe some of the points carry over into a more general "write your configurations in your existing programming language" concept.

* mutability in test suite using python syntax - this is icky but done.


