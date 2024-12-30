The Microtonalist application uses the following special thread:

* **The GUI Thread**, where the GUI framework dispatches events. In case of JavaFX, this is the JavaFX Application Thread. This avoids adding synchronization for the GUI code.
* **The Business Thread**, where (most of) the domain model runs. This avoids adding synchronization for the domain model (business logic) code.
* **A thread for each track**. This makes sure all MIDI messages that flow through a track are coming from a single thread and avoids adding synchronization for track related code, such as for `Tuner`s. Note that `Tuner` instances should not be shared between tracks.
* **MIDI threads**, automatically managed by the Java MIDI implementation (e.g. the CoreMidi4J library). The MIDI low-level implementation decides how this threads are managed and the application needs to take them into account to make sure no race conditions occur.
* **Worker threads**, automatically managed by Scala's parallelism `Future` API. For example, doing an async read of a file uses a `Future` which submits the task to a Scala-managed `ExecutorService`. The result should be submitted (back) to the Business Thread.

The above special thread do not exclude the presence of a main thread.