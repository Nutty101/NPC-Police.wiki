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
