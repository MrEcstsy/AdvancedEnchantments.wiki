There are a few other options for further customization when creating enchantments. These options are not required for basic enchantments:

```yml
<enchantment_name>:
  display: "<enchantment_display>"
  description: 
    - "<enchantment_description>"
  applies-to: "<applies_to>"
  type: 
    - "<triggers>"
  group: "<group>"
  applies:
    - <material>
  settings:
    <setting>: <value>
  levels:
    <level_number>:
      cooldown: <number>
      chance: <number>
      conditions:
        - type: <condition>
      effects:
        - type: <effect>
```

`settings` \
This is used to dictate special settings for specific enchantments. A full list of settings can be found [here](https://github.com/MrEcstsy/AdvancedEnchantments/wiki).

`cooldown` \
This is the length of time (in seconds) between enchantment activations. The default value is 0 seconds if no cooldown is specified.

`chance` \
This is the chance (0-100) of the enchantment activating when the trigger is activated. The default value is 100

`condition` \
Require a certain placeholder to be parsed for enchant to activate
Have as many conditions as you want
In depth guide on conditions can be found [here](https://github.com/MrEcstsy/AdvancedEnchantments/wiki)