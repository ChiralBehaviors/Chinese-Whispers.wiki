A list of things to do.

## Consensus

Currently, each node determines failure of other members independently.  There are several nice, scalable consensus protocols for gossip that could easily be incorporated.  Incorporating consensus would provide very strong group membership semantics.


## Break out the ALL_IDS hack into a fourth HELLO message.  

Right now it's kind of slid under the rug in the initial gossip - which is quite ugly, and the reply - which is okay.  Really needs to be its own message, triggered off of an empty digest list when discovering.

## Hierarchical Gossip

The current scheme works well for moderately sized groups, but can get expensive quickly.  All the cool kids create hierarchical structures based on the IP subnet.  This allows inexpensive gossip within the subnet and the correspondingly quick information dissemination and failure detection there.  Between subnets, gossip is less frequent.  I have some nice papers outlining this strategy and seems like it will be easy to modify the current code base to accommodate this.


