## Tuning list is updated in the domain model

* When the `Composition` is updated, `CompositionSession` publishes a `CompositionUpdatedEvent`.
* `TuningSession` subscribed to `CompositionUpdatedEvent` and receives it. It updates its `tunings` and `tuningIndex` members and publishes a `TuningsUpdatedEvent` which contains both `tunings` and `tuningIndex`.
* `TuningListViewModel` subscribed to `TuningsUpdatedEvent` and receives it. It updates its `tuningListProperty` which is bound to the list UI control with tunings. Both the elements of the list and the current selection may be modified.

## User changes the selected tuning via mouse

* The user selects a tuning from the tuning list in the UI with their mouse (the keyboard arrow manipulation is treated in another section). The UI is thus optimistically updated.
* The listener method for the selected index is called in `TuningListViewModel` which publishes a `ChangeTuningEvent`.
* `TuningSession` subscribed to `ChangeTuningEvent` and receives it. It updated the current tuning and publishes a `TuningChangedEvent` with a confirmation.
* `TuningListViewModel` subscribed to `TuningChangedEvent` and receives it. It confirms the update of the currently selected tuning or amends it with a different one if the domain model decided so.

## User changes the selected tuning via up/down arrow keys

* The user presses down arrow key for example.
* The keyboard event is caught at a list UI control ancestor so it doesn't matter if the list does not have the focus.
* The listener method for the keyboard event is called in `TuningListViewModel` which publishes a `ChangeTuningEvent`.
* Same as above, `TuningSession` subscribed to `ChangeTuningEvent` etc.

## User triggers a tuning change via MIDI

* The user presses the middle pedal of their piano for example which is configured to switch to the next tuning and the MIDI CC message is sent.
* `TuningChangeProcessor` uses its `TuningChanger` `Plugin` which decides `NextTuningChange`. It publishes a `ChangeTuningEvent`.
* Same as above, `TuningSession` subscribed to `ChangeTuningEvent` etc.