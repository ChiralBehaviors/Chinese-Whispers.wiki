Welcome to the Chinese-Whispers wiki!

This system is a gossip based state replication service.  The system uses UDP datagrams for network messaging transport.  The result is a very light weight system that does not consume a lot of CPU or network bandwidth to provide these services.

The system provides a model where each node may have one or more pieces of binary replicated state.  Each piece of state is assigned a unique identity within the system and these pieces of state may be updated or deleted.

* [System design and architecture](https://github.com/Hellblazer/Chinese-Whispers/wiki/System-Design-and-Architecture)
* [Instance construction](https://github.com/Hellblazer/Chinese-Whispers/wiki/Instance-Construction)
* [Usage](https://github.com/Hellblazer/Chinese-Whispers/wiki/Usage)