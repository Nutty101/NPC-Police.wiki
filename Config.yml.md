```   
#################################################
# General settings for the plugin
#################################################
# Default language to use for the plugin.  en-default is the file that is wrote out by the plugin each startup. You can however copy that file to a new one aka sp-mx for spanish-mexico and then edit that. Put sp-mx after language and it will use that language for the plugin.
language: en_def

##########################################################
# Database connection information  (DBType = sqlite,mysql)
##########################################################
database:
  type: sqlite
  name: somedatabasename
  port: 3306
  host: 127.0.0.1
  login: login
  password: password
  table_prefix: npcpolice

#################################################
# GUI Configuration
#################################################
gui_menu_blocks:
  player_payment_menuitem: GOLD_INGOT
  pay_others_menuitem: IRON_FENCE
  list_wanted_menuiten: REDSTONE
  list_escaped_menuitem: PAPER
  close_menu_menuitem: REDSTONE_BLOCK

#################################################
# Detection Settings
#################################################
detection_sound_levels:
  chest: 1
  frame: 1
  wood_floor: 1
  stone_floor: 1
  wool_floor: 0.1

#################################################
# Global Settings
#################################################
global_settings:
  groups:
    wanted_criminals: WANTEDCRIMINALS
    jailed_criminals: JAILED
    escaped_criminals: FUJITIVES
  bounty:
    ### Damage bounty is per damage hit point taken. So if the default is 25 per hitpoint, a diamond sword could add (7*25 = 175 bounty)
    damage: 76
    escaped: 1500
    murder: 2400
    jailed_pvp: 10
  times:
    ###  Times relate to how much is added or subtracted per second based on the users current status (Only when online)
    jailed_bounty: -20
    escaped_bounty: 1
    wanted_bounty: 0
    outofcell_day: 0
    outofcell_night: 0

  npc:
    max_warning_damage: 3
    max_distance_guard: 25
    protect_only_assigned: false
  player_notices:
    ### The distance is the maximum distance that a user can hear the notice. Use -1 for unlimited and instant messages.
    ###
    ### The delay is how many seconds it will wait before sending to an online player. It's based on how many blocks away
    ### they are. So a 0.5 delay for a user 60 blocks away would take 30 seconds to show up in the chat for them. Where as
    ### a player only 5 blocks away would get that same notice in 2.5 seconds.
    escaped:
      distance: 125
      delay: 0.2
    arrested:
      distance: 125
      delay: 0.4
    murder:
      distance: 125
      delay: 0.3
    theft:
      distance: 125
      delay: 0.3

#################################################
# Event Commands
#################################################
event_commands:
  npc_warning: []
  npc_alertguards: []
  npc_noguards: []
  npc_murdered: []
  player_wanted: []
  player_arrested: []
  player_escaped: []
  player_released: []
  
```