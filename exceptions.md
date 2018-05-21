catch(Exception e){;} and same in other languages: ritualistic hiding of exception (perhaps to satisfy type signature?) but if it's happened then something else is going to break more obscurely later, quite likely.

exiting process rather than exceptions, when used in a commandline tool: modularity of using this code in other environments: eg test suite, web server

be eager to throw, but be very sparse about catching: only catch if you genuinely can do something about the exception, rather than eg to log something and then ignore it. c.f. erlang style of basically letting exceptions go all the way up to killing a whole process

