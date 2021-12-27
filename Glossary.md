Below is a quick list of terms we use when discussing different areas of the template. These terms are not always 100% correct but we prioritised creating a list of terms that don't have overlap and make a clear distinction.

### **CASE**
Block of code that can be called in the init field of a unit or vehicle. The case contains all the calls to the various pieces of equipment this unit/vehicle needs; from uniforms to grenades to their primary weapon.

Example: 

```
//Zugführer
    WHR39_PC = ["WHR39_PC", {
        params ["_unit"];

        [Ger_Uni_PC] call Olsen_FW_FNC_AddItem;
        [Ger_Hat_Officer] call Olsen_FW_FNC_AddItem;
        [GEN_Face_r] call Olsen_FW_FNC_AddItemRandom;

        //Assigned Items
        GEN_Default_Equipment_Set;
        GEN_Leader_Equipment_Set;

        //Primary Weapon
        WHR39_Weapon_Leader;

        //Secondary Weapon
        WHR39_Weapon_Secondary;

        //Extra
        [Ger_Gren_Frag_M24,1] call Olsen_FW_FNC_AddItem;
        [Ger_Gren_Smoke_W,2] call Olsen_FW_FNC_AddItem;
    }];
```

### **Loadout**
A loadout file for a specific nation in a specific year. The loadout files contain Cases.

Example: `loadoutWHR39.sqf`

### **Gear Definition**
A gear definition (or gearDef for short) is an entry in a gearDef file marked with the `#define` keyword.

Some examples:
```
#define Ger_Weap_K98_E                  "LIB_K98"`
#define Ger_Uni_S3_r                    ["U_LIB_DAK_Sentry"],["U_LIB_DAK_Sentry_2"]`
#define Nor_Vest_Officer                "V_NORTH_Nor_Belt_Officer"
```

### **GearDef file**
A file containing gear definitions, usually located in the customization/geardefs folder.

Example: `gearDefGerAfrica.sqf`

### **Loadout macro**
This is technically a gear definition but placed inside a loadout file. They actually point to gearDefs in gearDef files and help reduce code duplication in Cases and to allow for some randomisation.

Example:
```
#define WHR44_Weapon_Rifleman \
        [ \
            [ \
                [Ger_Vest_K98], \
                [Ger_Mag_K98,1], \
                [Ger_Acc_K98_Bayo,1,"uniform"], \
                [Ger_Weap_K98], \
                [Ger_Mag_K98,12,"vest"] \
            ],[50], \
            [ \
                [Ger_Vest_G43], \
                [Ger_Mag_G43,1], \
                [Ger_Weap_G43], \
                [Ger_Mag_G43,6,"vest"] \
            ],[30], \
            [ \
                [Ger_Vest_StG44], \
                [Ger_Mag_StG44,1], \
                [Ger_Weap_StG44], \
                [Ger_Mag_StG44,6,"vest"] \
            ],[20] \
        ] call Olsen_FW_FNC_AddItemRandomPercent;
```