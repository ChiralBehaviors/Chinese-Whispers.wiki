Welcome to the Chinese-Whispers wiki!

This system is a gossip based state replication service.  The system uses UDP datagrams for network messaging transport.  The result is a very light weight system that does not consume a lot of CPU or network bandwidth to provide these services.

The system provides a model where each node may have one or more pieces of binary replicated state.  Each piece of state is assigned a unique identity within the system and these pieces of state may be updated or deleted.  Note that because this is a datagram based service, each unique piece of replicated state is limited in size - you can't use this system to replicate a bunch of even moderately large pieces of state.

This service designed to quickly and cheaply replicate small pieces of state that are key to setting up to larger contexts that can more efficiently maintain larger segments of state.

* [System design and architecture](https://github.com/Hellblazer/Chinese-Whispers/wiki/System-Design-and-Architecture)
* [Instance construction](https://github.com/Hellblazer/Chinese-Whispers/wiki/Instance-Construction)
* [Usage](https://github.com/Hellblazer/Chinese-Whispers/wiki/Usage)