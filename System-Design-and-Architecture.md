# Hybrid System

Chinese Whispers is a hybrid system in that it combines both a gossip protocol and a ring formed of its members to quickly, cheaply and reliably replicate state changes throughout its member nodes.  

# Gossip Protocol

The gossip protocol is based on the paper [Efficient Reconciliation and Flow Control for Anti-Entropy Protocols](http://academic.research.microsoft.com/Paper/5202041.aspx).  This protocol replicates state and forms both a member discovery and failure detection service. Periodically, the protocol chooses a random member from the system view and initiates a round of gossip with it.  A round of gossip is push/pull and involves 3 messages.

For example, if node A wants to initiate a round of gossip with node B it starts off by sending node B a gossip message containing a digest of the view number state of the local view of the replicated state. Node B on receipt of this message sends node A a reply containing a list of digests representing the updated state required, based on the received digests. In addition, the node also sends along a list of updated state that is more recent, based on the initial list of digests. On receipt of this message node A sends node B
the requested state that completes a round of gossip.

When messages are received, the protocol updates the endpoint's failure detector with the liveness information. If the endpoint's failure detector predicts that the endpoint has failed, the endpoint is marked dead and its replicated state is abandoned.

# Ring Creation

Chinese Whispers extends the gossip protocol by dynamically creating and maintaining a ring of the members that allows the system to quickly broadcast state changes throughout the system.  However, due to the nature of the system, incomplete views of the system and differing views by members prevent this from being a completely foolproof broadcast system.  Instead, the system leverages the ring structure as a supplement to random gossip of the system.  Combined, the ring provides a high speed mechanism to spread new state throughout the system and the random gossip protocol to bootstrap and maintain the ring as well as fill in the inevitable gaps in a loosely coupled distributed system.

# Reliance on Time

One of the main reasons why the system works as well as it does is the the way it uses time.  As mentioned elsewhere, Chinese Whispers requires NTP to ensure that clock skew between nodes is minimal.  We make use of time in the state replication logic, where we order state by system timestamp.  However, all this really requires is that the owning node of the state doesn't have its clock whacked out - i.e. it doesn't need to be synchronized with any other node as long as its own clock is monotonic and any state changes happen at greater than the clock frequency (i.e. >= 1 millisecond).

However, the failure detectors in the system all have to deal with time as they all fundamentally work by timeout.  Because gossip is random and quite erratic, clean, consistent heartbeats are rather impossible.

# Heartbeat state

If there are no state changes on a node, then the liveness of the node is not propagated throughout the membership.  Consequently, nodes can be determined to be dead even though they are quite alive.  There's a number of ways to solve this, but a simple mechanism is to create a special internal heartbeat state and update that every N gossip cycles.  Eventually, we're going to send additional meta information such as suspicion matrices so we can then commandeer the heartbeat state for this.

# Failure Detection

Failure detection in gossip systems is tricky.  Unless the gossip is not randomized, the communication between members is purposefully randomized. The upshot is that if you're relying on intercommunication between endpoints to indicate the liveness of endpoints, you're going to be one frustrated puppy.

In Chinese Whispers, I take a different approach.  The liveness of an endpoint is represented by the changing state that is replicated throughout the system.  This is why all the replicated state has a timestamp instead of a checksum, which would serve the same purpose of indicating state change.  When new state from node N shows up on node X, the failure detector uses the timestamp of the state as a proxy for the heartbeat.

This results in a kind of virtual heartbeat that propagates around the membership by virtue of very epidemics of the state replication gossip.  The upshot is that endpoints that may not have heard from node M will learn of its replication of live state to some other endpoint that eventually replicated itself to node M.