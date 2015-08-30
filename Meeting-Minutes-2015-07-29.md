# Discussion Notes

# Topics to discuss:
* Security﻿ (mrunalp)
* State (mrunalp)
* app classes - vmarmol﻿
* hooks

# Attendees:
* Alexander Morozov
* Brandon Philips
* Daniel Dao Quang Minh
* Jonathan Boulle
* Mrunal Patel
* Vishnu Kannan
* Michael Crosby
* Vincent Batts

# Minutes:
* hooks
  * everything looks good and it should get merged soon
* state
  * https://github.com/opencontainers/specs/issues/72
  * open question:
    * How do I determine only the rootfs of the container?
    * Will cgroup unified hierarchy be accounted for in the recorded state?
    * Getting on the minimal required state
  * crosbymichael said he’ll take point
* config.json: splitting out container vs. host-specific data
  * multiple files, but to differentiate for host
  * mutable vs. immutable
  * container creation vs. after it’s running
  * helps a lot with updates to container
* security
  * selinux and seccomp
  * Profiles approach?
  * profiles are for higher level tooling
  * as long as we expose all settings, until there is a vocabulary for these types of container asks, and runtime provides
  * wait until windows/freebsd/etc coming along to unify the wording around this
  * mrunalp will take point
* app classes
  * a way to express the class an application is in
  * vish to open an issue with use cases
* cgroup namespaces
  * aditya was working on other migration features
  * this will be a long-term solution, but not of immediate benefit
  * https://github.com/opencontainers/specs/issues/66#issuecomment-125859561 
* cgroup mount
  * root is r/o
  * app can refuse cgroups; ask for r/o access; ask for r/w cgroups for sub-containers
  * philips to take point on this
  * vish - should we consider an introspection API
    * like a procfs layout?
    * cgroups is a known pattern, but is limited to only cgroups (e.g. cpu cores vs. shares)
    * crosbymichael - is this something we could wait on?
    * for now, we need access to cgroups, but we can punt on this for now
* opening up the meeting
  * broadcast the hangout for folks to watch r/o
  * share the mailing list. make it publically viewable.
  * https://groups.google.com/a/opencontainers.org/forum/#!forum/dev
  * dev@opencontainers.org