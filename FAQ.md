## How to disable enchantment?
In the `config.yml` there is a `Enchantments.Disabled` section, where you can provide names of enchantments you want to disable:
```yaml
  Enchantments:
    # List of disabled custom enchantments.
    # Use enchantment file names from the 'enchants' folder without the file extension.
    # For example, to disable 'Explosive Arrows' enchantment you have to add 'explosive_arrows' to this list.
    Disabled:
      - enchant_name
      - other_enchant
```
Enchantment name is the same as enchantment config file name in the `/enchants/` folder.  
**Note:** You have to restart the server to apply changes.