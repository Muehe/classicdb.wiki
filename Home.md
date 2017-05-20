## Welcome to the classicdb wiki!

### Links
- [Readme](https://github.com/Muehe/classicdb/blob/master/README.md)
- [Changelog](https://github.com/Muehe/classicdb/blob/master/CHANGELOG.md)

### Known issues
- There is a bug on some servers, they will not send a UNIT_QUEST_LOG_CHANGED event for looting a quest item. This means item type objectives will not be updated from 0/x until some other quest change triggers a UQLC event (accepting/completing/finishing a quest or progressing objective type other than 'item'). Since there is a server-side fix available and this is a minor bug (use GUI button if you want to force update) I decided not to hack around that. If you see your item count on the map is not updated between starting and finishing collection of an item, make your server provider aware of this commit, which fixes that bug: [cmangos/mangos-classic@360c386](https://github.com/cmangos/mangos-classic/commit/360c3865080c696cfeb51cb0e62d80df4d9b20dd)
- Redraw available quests on level up event missing (`UNIT_LEVEL` with `arg1 == "player"`).
- Quest 312 showed weird icon.
- Quest 415 shows as available though it isn't.
- Quest starts sometimes show in the wrong zone (autoplot?).
- Need to filter instant finish (sub-)quests from quest starts (e.g. quest 403).
- Quest end not always showing over quest starts.

### ClassicDB TODO List
- Constant note colors between quest log updates.
- Hide profession and event quests unless available.
- Add option to hide gray quests, show quests that will be available soon as silver exclamation mark.
