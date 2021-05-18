# Configuration through Python Objects

I work on [Parsl](http://parsl-project.org/), a Python workflow library. In 2016, we switched from a JSON configuration format to configuration using Python objects: [commit](https://github.com/Parsl/parsl/commit/0a2b647300120f730543ef492c34bf81d88f25ef), [issue #133](https://github.com/Parsl/parsl/issues/133)

This file contains some of my opinions on experiences since then. It started as some notes I made while I was wondering about making a submission to [CONFLANG 2021](https://2021.splashcon.org/home/conflang-2021).

## What we had before, and what it turned into



## Misc notes to sort

* why this works for python: we're a python library. so "users" are already in python mode: at the very least for syntax (which IMO is a *major* stumbling block: familiarity rather than which syntax is best) and later on for more advanced stuff

* maybe a mistake we made: conflation of composing the components, with configuring the componetns.
   - object construction at config time
   - leads to a .start() method that is the "real start" time
   - logging happens too early: before the init call, because we construct all the stuff before init. can't log errors in constructors.
   - tendency to put "interesting behaviour" into constructor - that's not "config-like", that's "component-like"
   - interaction with plugins: you plug in a plug in by configuring it. nothing more. that's pretty natural.
   - conflating components and configs means configs are "single use" per python process. once it's imported and used, it's been used. there's no mechanism to instantiate a config multiple times... (and deep copy has same issues as covered in the serialisation section)
   - no clear distinction between plugging in a plug in and "configuring" it - this can be an advantage too. no separate "config file" that is interacted with differently to everything else.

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

* user familiarity:
   * users who internalise that this is "just a python expression" - one user for example made a list of executors by mapping over a list of hostnames.
   * other users, who still see this as a text file, find grating with eg variable use "what does this symbol mean?" because it was jarring that it was just a variable.
   * same vein: use of helper functions - eg get_all_checkpoints(). This is just an expression of type List[filename]. But it looks like a keyword driven mode - leading to questions like "what other modes are there?" which is weird phrasing in python land (even though its a legitimate question)

* config file loading
    - python lets you dynamically load and run python code - so you can load a config file based on eg a command line parameter.
    - but those are in some sense "special" (or at least different to normally imported files) and that sometimes causes trouble - eg interacts weirdly with serialisation (which we do lots of, over the network).

* effectful config loading: at present, if you run pytest, it loads a bunch of config files (beacuse it loads *all* .py files to look for tests) and some of those are effectful-on-import - for example, generating network traffic to determine own IP address. (generally bad to write effectful-on-import stuff from a python perspective, but from a config-in-a-config file perspective, just want to write out your config and not do more awkward stuff that we've done) - clash of what is right for python (dont' do stuff just for importing) vs what is right for configuration files (write the config file with as little fluff round it as needed).
  - cannot "re-use" a config because its active componetns not a config. need a whole new python process (perhaps?) and cannot duplicate configs without further support (see other comment(s) on deepcopy)

language features benefited from mostly:
  * familiar syntax (identical to what people are already using)
  * simple variables
  * imports
  * documentation like any other API parameters: urge to document as successful (or as unsuccessful) as documenting the other APIs - tooling aligns (eg sphinx) and generated documentation is bundled in with other stuff: there is no difference between "configuration" and other parts of the API - I think this has led to us having a much more aligned/tracking/up to date documentaiton for configuration because it lives right there.  Python native help: at REPL, `help(SlurmProvider)` or sphinx rendered.

* typeguard
   - python has type annotations. (yes, for years)
   - typeguard can check types for us
   - potential to have statically checked config files with mypy
   - language server - text editor annotations - no different than any other API call.

* embedding other language fragments
   * eg. slurm configuration prefixes
      - show a slurm .submit file with #headers
   * pretty ugly. multiline literals in python are ugly either with \n or """ syntax. although """ looks nicer. but it's doable.

* embedding configs inside other configs, not as files: same python config style works for workflows themselves, which can then embed a workflow 

why this isn't an approach i recommend for everyone:
  * principal benefit (to me) is that users are already in pythonbrain, so python is the obvious candidate. especially given our workflow library principle which is write your stuff as an embedded python DSL sort of thing.  If you aren't making sometihng very strongly python oriented, then probably most of these benefits disappear.
  * but maybe some of the points carry over into a more general "write your configurations in your existing programming language" concept.

