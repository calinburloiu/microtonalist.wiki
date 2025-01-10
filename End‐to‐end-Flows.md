# Common Flows

## Domain model updates selected tuning in GUI

* A tuning change occurs in `TuningSession` and a `TuningChangedEvent` is published via `Businessync`.
* `TuningListViewModel` subscribed to `TuningsUpdatedEvent` and receives it. It updates its `tuningListProperty` which is bound to the list UI control with tunings. Both the elements of the list and the current selection may be modified.

# Main Flows

## User opens a composition

* A file open is triggered from GUI or when the app starts.
* `CompositionService#open` is called which submits code to be run on business thread.
* `CompositionSession#read` is called which in turns calls `CompositionRepo#readAsync`. The `Future` returned is collected on the business thread via `Businessync#run` and is used to update `CompositionSession` with a new current composition.
* [Tuning list is updated from the domain model](#Tuning-list-is-updated-from-the-domain-model)

## User refreshes a composition

* A _refresh_ may happen via Refresh command or by changing a composition file or one of its dependencies. The difference between them is that the former performs a forced refresh by clearing from all caches the resources used in the composition. This causes every composition resource dependency to be read again.
* `CompositionService#refresh` is called is which submits code to be run on business thread. The Refresh command requests to `handle` via `Businessync` a `InvalidateCacheEvent` for every resource dependency of the composition.
* Same as in [User opens a composition](#User-opens-a-composition), "`CompositionSession#read` is called [...]".

# Setup View

## User updates track setup from tracks file

* `TrackSetupService#readTracks` is called with URI.
* `TrackSetupSession` is requested to read a tracks file.
* The `Track`s instances are synchronized with the information from the file by using `TrackManager`.
* `TrackSetupSession` publishes `TracksUpdatedEvent`.
* `TrackSetupViewModel` subscribed from UI to `TracksUpdatedEvent` and updated the GUI-bound properties.

## User updates track setup from UI

* Update methods from `TrackSetupService` are called.
* `TrackSetupSession` is updated.
* Same as in [User updates track setup from tracks file](#User-updates-track-setup-from-tracks-file), "The `Track`s instances are synchronized [...]".

# Scale View

## User updates a scale from UI

* When the user updates a scale from the UI, `ScaleViewModel` calls `ScaleService#updateScale`.
* `ScaleService` updates the `ScaleRegistry` from the business thread. The latter publishes a `ScaleUpdatedEvent`.
* `CompositionSession` subscribed to `ScaleUpdatedEvent` and updates the composition.
* Tunings are updated, see [User opens a composition](#User-opens-a-composition).
* `ScaleViewModel` subscribed to `ScaleUpdatedEvent` and confirms the change.

# Compose View

## User updates a composition from UI

...

# Play View

## Tuning list is updated from the domain model

* When the `Composition` is updated, `TuningService#updateTunings` is called which updates `TuningSession` with the new tuning list. The latter updates the current tuning and publishes a `TuningChangedEvent`.
* [Domain model updates selected tuning in GUI](#Domain-model-updates-selected-tuning-in-GUI)

## User changes the selected tuning via mouse

* The user selects a tuning from the tuning list in the UI with their mouse (the keyboard arrow manipulation is treated in another section). The UI is thus optimistically updated.
* The listener method for the selected index is called in `TuningListViewModel` which calls `TuningService#changeTuning`.
* `TuningService` updates the `TuningSession` from the business thread. The latter updates the current tuning and publishes a `TuningChangedEvent` with a confirmation.
* `TuningListViewModel` subscribed to `TuningChangedEvent` and receives it. It confirms the update of the currently selected tuning or amends it with a different one if the domain model decided so.

## User changes the selected tuning via up/down arrow keys

* The user presses down arrow key for example.
* The keyboard event is caught at a list UI control ancestor so it doesn't matter if the list does not have the focus.
* The listener method for the keyboard event is called in `TuningListViewModel` which calls `TuningService#changeTuning`.
* Same as in [User changes the selected tuning via mouse](#User-changes-the-selected-tuning-via-mouse), "`TuningService` updates the `TuningSession` [...]".

## User triggers a tuning change via MIDI

* The user presses the middle pedal of their piano for example which is configured to switch to the next tuning and the MIDI CC message is sent.
* `TuningChangeProcessor` uses its `TuningChanger` `Plugin` which decides `NextTuningChange`. It calls `TuningService#changeTuning`.
* Same as in [User changes the selected tuning via mouse](#User-changes-the-selected-tuning-via-mouse), "`TuningService` updates the `TuningSession` [...]".

## Tuning keyboard widget is updated from the domain model

* Same as in [Tuning list is updated from the domain model](#Tuning-list-is-updated-from-the-domain-model), "`TuningSession`  [...] publishes a `TuningsUpdatedEvent` which contains both `tunings` and `tuningIndex`".
* `TuningKeyboardViewModel` subscribed to `TuningsUpdatedEvent` and receives it. It updated the tuning for each pitch class key with `tunings(tuningIndex)`.

## An invalid composition is read

* The user opens a composition or the current composition is refreshed and the file read or one of its dependencies is invalid.
* The reading of the composition occurs in `CompositionSession` by calling `CompositionRepo#readAsync`.
* `CompositionSession` intercepts the error and does not update the current composition. Instead publishes an `InvalidCompositionEvent` with details about the error.
* The UI (probably the main scene) subscribed to `InvalidCompositionEvent` and receives it. It shows a modal dialog with details about the error.
* When the dialog is dismissed the previously loaded composition (if any) is still loaded and the user may continue to use it. Although it might not be on the disk, it is still loaded in memory.