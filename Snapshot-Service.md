# Overview

CQRS allows events to be replayed to recreate the current state of an aggregate. However, as the number of events to be replayed increases, this operation can become more and more resource intensive. Snapshots allow the state of an aggregate to be captured at regular intervals, ensuring that only a small number of events would need to be replayed after the latest snapshot is applied.

The Snapshot Service has two primary tasks: reading a snapshot and writing a snapshot. When a command comes into the system, an aggregate is rebuilt from it's previously stored events. If a snapshot service is enabled for the aggregate, then the latest snapshot is read and any later events not present in the snapshot are applied. It is here that the efficiency gains from using snapshots will be seen.
