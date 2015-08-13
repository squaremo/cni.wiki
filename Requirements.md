# CNI API requirements

## From rkt

Populate a namespace given a set of network names; for `rkt` the
configurations corresponding to the names are stored in files in a
directory. The arguments given to the plugin come from a few sources:

 * `CNI_CONTAINERID`: the pod identifier, passed in
 * `CNI_NETNS`: constructed inside the networking code.
 * `CNI_IFNAME`: constructed while adding the networks to the pod, by
   appending an index to a constant prefix

The plugin executables are found in `$CNI_PATH`, and executed "by
hand"; this is a place the CNI library could help.

The responses are filled into the runtime networking configs, which
are ultimately written into the pod filesystem (for recovery
purposes?).

Questions:
 * Where are routes returned by the plugin set up? (Answer: as part of ipam.go#ConfigureIface, which the plugin is supposed to call)
 * Where do port forwards fit in -- ought they be the responsibility
   of rkt, or CNI?

## From Kubernetes

The way Kubernetes currently works, since it uses Docker but wants to
share the network stack among containers in a pod, is to create an
"infra" container, then use `--net=container:$infra` to share its
network stack and namespace with the other containers in the pod.

Currently, pluggability of the network is addressed by "southbound
networking hooks":
https://github.com/GoogleCloudPlatform/kubernetes/pull/5069. Another
presently unmerged PR has a necessary refinement (get the IP address
from the plugin rather than from `docker inspect`):
https://github.com/GoogleCloudPlatform/kubernetes/pull/9646

The southbound hooks run after the infra container is started, but
before the other containers are started, and call out to a plugin
named when the kubelet is started. The plugin protocol is detailed
here:
https://github.com/rajatchopra/kubernetes/blob/7857aa77512d99f23bc9d01c83db04f110f0ce7f/pkg/kubelet/network/exec/exec.go#L17

There are four possible actions (taking into account the unmerged PR):

 * init: start anything the plugin needs to start
 * setup: populate an infra pod's namespace
 * status: get the IP address for a pod
 * teardown: remove interfaces from the infra container

"status" was added, rather than the IP being returned by "setup",
because it fit better with Kubernete's predilections, but this doesn't
seem a hard
constraint. https://github.com/GoogleCloudPlatform/kubernetes/pull/9646#discussion_r36239842
(Though there is the suggestion that the IP address might change,
which seems .. odd?)

A CNI-integrating Kubernetes would need to execute a named plugin to
populate a net namespace (the infra container's net namespace), and be
able to get the IP address back again (possibly polling for it -- but again,
not sure why this is the case).

## From runc (?)

As a reference implementation of the container format, it is not
really appropriate to link `runc` with networking code (if things can
be accomplished another way). It's also unlikely that people will want
to use `runc` without a wrapper providing certain conveniences
 (e.g., see future Docker).

However, using a fairly minimal container runtime is a good
motivating case for the "minimal" (making the least assumptions)
functionality of CNI.

As an artefact, I would suggest a CLI command that wraps `runc` (or
whatever else) such that it runs in a namespace populated with network
interfaces. Network configurations come from a directory; that
directory comes from an environment entry with a default.

    $ cni exec --net=weave,local -- runc

(One problem is that runc seems to require a network namespace
*hard-wired* into its config file; i.e., you can't easily run it as
`ip netns exec abc123 runc ...`. Possibly `cni` could take the net
namespace from `runc`s config.json, when told to do so).

## From future Docker

If Docker uses `runc` as the container exec, it would probably want to
be able to populate a namespace given a list of network configurations
that it sources itself (i.e., not read from a directory).

Can it build its idea of services on top of this? Yes of course, but
it may have to give some of the ideas of "encapsulation" that
libnetwork has, i.e., not leaking container IDs, network names, etc.

## From Weave (as a plugin)

The bridge plugin suffices for using Weave, assuming that the router
is running. A Weave IPAM plugin would be fairly easy to produce.

There is a small wart, which is ultimately Weave's problem, but might
be worked around by adding an option to the bridge plugin (for setting
"tx off" on the veth pairs that are created -- long story).
