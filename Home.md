See also [Requirements](Requirements)

## TODO

### CLI tool

 * more options for CLI -> more features in API
   * add all nets (default behaviour?)
   * remove all nets
   * add/del net by name
     * del a network -- how do I know the interface name?
       (get a config back from adds?)
   * list nets available
   * list nets attached

 * wrap other commands `cnitool wrap -- blah ...`
 * use namespace from config.json (i.e., from runc config)

 * interface vs via routes

### Doc

 * godocument the API

### Niggles

 * parsing the result to exec then ignoring it for Del

## Questions

 * Do we expect this to be usable on anything other than Linux? (the plugins, and the ConfigureIface thing, rely on netlink and iptables)

 * Where should environment variables be taken into account?
   * Could the environment vars be encoded as a struct, then processed
     by exec, rather than []string

 * How do interface names get constructed, and how are they associated
   with networks when deleting later (for the CLI for instance)? (A
   return value, somehow? I think rkt uses the return value)

 * including the []bytes in the struct, so it can be passed on to the
   plugin, is kind of a pain. Is there a better way of encapsulting
   that.

### Refactoring

 * Ways of finding the plugin path
 * Loading network configurations (look at rkt)
 * skel -> pkg/plugin (if there's other stuff that could be there)

### Done

 * [x] name of network is given in JSON, not in filename
 * [x] deal with plugin error returns
 * [x] ExecAdd v execPlugin. One constructs an env, one inherits it --
   so perhaps it could be factored into `ExecPlugin(..., env
   []string)` in pkg/invoke.
