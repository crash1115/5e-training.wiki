# Methods
These are the methods you can call from macros or your own module, if you so choose.

### CrashTNT.updateActivityProgress(actorName, itemName, newProgress)
Ex: `CrashTNT.updateActivity("Nazir", "Smithing Proficiency", 75)`

Params
- `actorName` is a string that matches the name of the actor that owns the Activity you'd like to change. It's case sensitive.
- `itemName` is a string that matches the name of the Activity you'd like to updatee. It's case sensitive.
- `newProgress` is an integer. This is the value you'd like to set the activity's progress to.

Returns
- Nothing. This method will update the selected Activity, replacing the value of the `progress` property with the value provided.



### CrashTNT.getActivitiesForActor(actorName)
Ex: `CrashTNT.getActivitiesForActor("Mary Sue")`

Params
- `actorName` is a string that matches the name of the actor you'd like to get activities for. It's case sensitive.

Returns
- An array of Activity objects



### CrashTNT.getActivity(actorName, itemName)
Ex: `CrashTNT.getActivity("Val Fletcher", "Craft Magic Armor")`

Params
- `actorName` is a string that matches the name of the actor that owns the activity you're trying to get. It's case sensitive.
- `itemName` is a string that matches the name of the activity you're trying to get. It's case sensitive.

Returns
- An single Activity object