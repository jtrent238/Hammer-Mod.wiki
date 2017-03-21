The Hammer mod config file can be found in the config directory as **_hammermod.cfg_**.

This config file can be a bit tricky to figure out, let me tell you what each thing means step by step.

Currently, you can set only 1 Custom Hammer.

```hammermod.cfg
# Configuration file

##########################################################################################################
# custom hammers
#--------------------------------------------------------------------------------------------------------#
# Custom Hammer Settings
##########################################################################################################

"custom hammers" {
    S:"Custom Hammer 1 Crafting Recipe"=XXX, NSN, NSN, 'X', Items.ingotIron, 'S', Items.stick
    S:"Custom Hammer 1 Description"=I'm A Custom Hammer
    B:"Custom Hammer 1 Enchantment Effect"=false
    S:"Custom Hammer 1 Internal Name"=CustomHammer1
    I:"Custom Hammer 1 Material Modifier"=16
    S:"Custom Hammer 1 Name"=Custom Hammer 1
    S:"Custom Hammer 1 Texture"=hammermod:\custom\custom_1
    S:"Custom Hammer 1 Tool Material"=IRON
    B:"Enable Custom Hammer 1"=false
}


```

``` B:"Enable Custom Hammer 1"=false ```  This line is to enable Custom Hammer 1. It can be set to true or false.

``` S:"Custom Hammer 1 Name"=Custom Hammer 1 ``` This line sets Custom Hammer 1's Name.

``` S:"Custom Hammer 1 Internal Name"=CustomHammer1 ``` This line is to set the Custom Hammer 1 Internal name:  it is what the game uses to recognize the hammer. It can be set to anything you want as long as it contains only (A-Z, 0-9, _, -) and **_NO_** spaces.

``` S:"Custom Hammer 1 Description"=I'm A Custom Hammer ``` This is the item lore/description for Custom Hammer 1.

``` S:"Custom Hammer 1 Tool Material"=IRON ``` This sets the hammers tool material (Custom Hammer 1). **_Currently Does nothing_**.

``` I:"Custom Hammer 1 Material Modifier"=16 ``` This is the modifier for the tool material (Custom Hammer 1).

``` B:"Custom Hammer 1 Enchantment Effect"=false ``` If true Custom Hammer 1 will glow like it's enchanted.

``` S:"Custom Hammer 1 Crafting Recipe"=XXX, NSN, NSN, 'X', Items.ingotIron, 'S', Items.stick ``` This is the crafting recipe for Custom Hammer 1. **_Currently Does nothing_**.