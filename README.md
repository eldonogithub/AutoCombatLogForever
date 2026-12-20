# Auto Combat Log Forever

Enables WoW's combat log file recording each time you log in or reload the UI.
This includes outdoor combat, dungeons, and raids.

Install the `AutoCombatLogForever` folder under `_forever_/Interface/AddOns`,
then restart WoW and enable it for all characters.

Logs are written by WoW under `_forever_/Logs`. The addon has no settings,
saved variables, minimap button, or dependencies. It does not enable advanced
combat logging or change the in-game Combat Log display.

You can stop recording for the current session with `/combatlog`. Disable the
addon to stop automatic recording on future logins. Other addons that control
file logging can override it; leave Details' instance-only automatic logging off.

Log files can grow during extended play. WoW manages the files; this addon does
not rotate or delete them.
