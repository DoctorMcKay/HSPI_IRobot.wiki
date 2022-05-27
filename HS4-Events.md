# HS4 Events

As of version 2, the iRobot plugin registers triggers and actions for use with HS4 events.

## Trigger

A new entry will be available under the trigger selection when creating an event in HS4: "iRobot: A robot is..."

Once you select this trigger option, you will be presented with two sub-options:

- A robot begins/is navigating the space
- A robot stops/is not navigating the space

Once you select one of these sub-options, you will be prompted to select a robot. These triggers are convenience features
intended to allow you to easily run events based on whether a robot is presently navigating your space. A robot is
considered to be "navigating" if the robot's Status is "Cleaning", "Returning To Home Base", or "Mapping Run" **and**
if its Job Phase is "Cleaning", "Returning to Home Base to Recharge", or "Finished, Returning To Home Base".

These triggers are redundant in that they could be functionally created using standard HS4 "A device's value is..."
triggers, but the combination of possible values to indicate a navigating robot would make such a trigger needlessly
complex.

If used as a **trigger** (the first entry in an event, or the first entry after an "OR IF" block), then the 
"A robot begins/is navigating the space" trigger will be activated when the robot changes from not navigating to
navigating. If used as a **condition** (after an "AND IF" block), then the trigger will pass only if the robot is
currently navigating. The inverse is true for the other sub-option.

### Example Event

[[/images/event_start_navigating.png]]

## Action

A new entry will be available under the action selection when creating an event in HS4: "iRobot: Start Favorite Job"

Once you select this action option, you will be prompted to select a robot and a favorite job. This won't work unless
you've already saved a [favorite job](Favorite-Jobs) for that specific robot.

When the event is run, this action will start the selected favorite job (as long as the robot is ready to start a new job).

### Example Event

[[/images/event_start_favorite.png]]
