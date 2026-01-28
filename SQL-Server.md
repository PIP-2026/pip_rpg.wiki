# Database: ´pip_rpg´

## ´groups_npc´
🗝️id<br/><i>int(11)</i>|name<br/><i>varchar(128)</i>
---|---
1|system

## ´input´
🗝️session_id<br/><i>int(11)</i>|times_buttons_clicked<br/><i>int(11)</i>|distance_moved<br/><i>int(11)</i>|etc<br/><i>int(11)</i>
---|---|---|---
-|-|-|-

## ´interaction_npc´
🗝️session_id<br/><i>int(11)</i>|🗝️npc_id<br/><i>int(11)</i>|times_talked_to<br/><i>int(11)</i>|lines_of_dialogue_skipped<br/><i>int(11)</i>
---|---|---|---
-|-|-|-

## ´npc´
🗝️id<br/><i>int(11)</i>|name<br/><i>varchar(128)</i>|group_id<br/><i>int(11)</i>|morale<br/><i>int(11)</i>
---|---|---|---
1|Tutorial Agent|1|99

## ´session´
🗝id<br/><i>int(11)</i>|started_at<br/><i>date</i>|ended_at<br/><i>date</i>|recorded_at<br/><i>date</i>
---|---|---|---
-|-|-|-

## ´time´
🗝session_id<br/><i>int(11)</i>|in_menus<br/><i>float</i>|in_exploration<br/><i>float</i>|in_dialogue<br/><i>float</i>
---|---|---|---
-|-|-|-

> [pip_rpg.sql](https://github.com/user-attachments/files/24881149/pip_rpg.sql)