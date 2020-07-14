# General API Methods

`public long currentWeek()` -> Returns the current week of the battlepass.

`public void setPassId(User user, String passId)` -> Sets the pass type of the specified user and gives rewards if set to premium.

`public Tier getTier(int tier, String passId)` -> Gets the Tier object for the specified tier and pass type.

`public int getRequiredPoints(int tier, String passId)` -> Gets the number of points required to reach the specified tier of a specified pass type.

`public void givePoints(User user, int points)` -> Gives the set amount of points to the user.

`public void reward(User user, int tier, boolean ignoreRestrictions)` -> Gives the rewards of a specified tier for every pass type to the user (it verifies they have that pass type).

`public void reward(User user, String passId, int tier, boolean ignoreRestrictions)` -> Gives the rewards of a specified tier for a specific pass type to the user (it verifies they have that pass type).