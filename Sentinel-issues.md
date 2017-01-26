**IMPORTANT:**   
  There are a couple of settings in the [configuration](https://github.com/mcmonkey4eva/Sentinel/blob/master/src/main/resources/config.yml) for Sentinel that can break this plugin's ability to monitor damage from the NPCs. 
  - *workaround damage*:
    - If this is set to true, the NPC Police plugin will not be able to track damage from the NPC to players. This will result in your NPC not being able to arrest the player and they will just die. Please make sure you set it to false if you are using NPCPolice and NPCs to arrest users.   
  - *enforce damage*:
    - This will let me track the damage, but I cannot abort the event so the player will be marked as arrested, yet they will not get arrested and die. Please make sure that you have this set to *false*.