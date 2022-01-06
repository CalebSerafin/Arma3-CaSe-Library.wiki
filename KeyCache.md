# KeyCache
KeyCache manages expiring key-value translations on a local machine. Generational GC Included for expiries.
In this case, a translation is the conversion from a key to a value.

# Problems That KeyCache Tries to Mitigate
* SQF Missions that use long descriptive key names a lot will end up sending these key names over remoteExec very frequently.
* Where values are are relatively expensive to calculate, but do not need to stick around permanently.
* General caching that may require expiries with an On-Dispose event.

# How KeyCache Works
* By default, translations can go stale and expire, this is preferable for a DNS-like implementation where the server holds all translations, and the client only needs to use a translation for a short period.
* KeyCache can be used as middleware before and after remote execution.
* Expiring translations use a generational garbage collector.
* Every time a translation is used, either by set, lookup, or refresh, the expiry is refreshed based on the time to live.
* KeyCache's functions are deterministic: If a translation expires but has not been deleted by the GC, all the accessor functions will still report it as non-existent.

# How KeyCache's Garbage Collector Works
* This garbage collector finds stale translations and deletes them.
* Generational GCs are based on life's tough truth that most objects die young. See <https://docs.microsoft.com/en-us/dotnet/standard/garbage-collection/fundamentals#generations> for a description.
* All new items are added to generation 0. If it not stale on this pass, it is promoted to generation 1.
* Generation 1 checks items at a slower pace. If items survive this pass, they are promoted to generation 2.
* Generation 2 checks items at an even slower pace. Items are not promoted past this point.

# Security
* By integrating the sample CfgRemoteExec, KeyCache's functions are blocked from being directly called from another machine. Only the server can directly directly call functions on clients.
* In `CaSe\Addons\core\modSettings.hpp`, uncommenting `__keyCache_security_publicVariableOverwriteMitigation` will place all used global variables in the localNamespace rather than missionNamespace.

# Overhead
Caching prefers overheads such as memory, some computation and maybe prefetching instead of multiple network fetches or recalculations.
It is up to your code's implementation on where you will decide to cache values.
The garbage cleaner also has overhead, however, it should be able to handle a large volume on a large mission without affecting FPS.

Below is a graph from a test with the A3-Antistasi mission.
69 Million items were registered for GC. As they were being added, an equilibrium of ≈300 thousand soon-to-be GCed items formed.
_(Note: Arrays can't handle more than 10 million items, and integers in scalars can't accurately represent all integers above 16 million.)_

![Imgur](https://imgur.com/jGww8Uq.jpg)

A naive analysis might be that GC caused those lag-dips.
However, the GC is consistently scanning, promoting, and deleting items as noted by the equilibrium.
The total amount of non-deleted objects becomes reduced proportionally to the frame rate.
The reduced framerate slowed down the stress-test script, causing it to add less items per frame.
It can be concluded that the GC outperformed the stress-test script.

# Examples

Soon™ ❤
