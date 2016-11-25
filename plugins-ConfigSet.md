# Plugin: ConfigSet

Set Starmade config files on startup (allows you to keep settings persistent through updates).
This plugin only modifies specific lines, so it's not going to change anything but what you tell it to.

## How To Use It
Without any configuration, this mod does nothing. In order to get it to set a configuration file, first you need to pick a confguration file in the StarMade folder to modify. For this I'm going to modify the weapon max ranges in the StarMade/data/config/blockBehaviorConfig.xml. This is a change that I commonly make on my servers as I like large sectors, but don't want to have a cannon max range of 10+km(It's a pita to hit anything at that range).

First step is to go to the stard/plugins/ConfigSet directory (it may also be in stard/plugins.disabled/ConfigSet if you have it disabled). In that directory you will need to create an identical directory path to the config file in the ConfigSet Directory. So in the case of the StarMade/data/config/blockBehaviorConfig.xml file, you will need to create the directory path StarMade/data/config/ inside the ConfigSet directory.

Next take your favourite text editor and create the configuration file you wish to modify. You will need to replicate the xml structure in an xml file that contains the config option you wish to modify. For our example, we'll create the file blockBehaviorConfig.xml inside the directory structure we created (StarMade/data/config/blockBehaviorConfig.xml in the ConfigSet directory).

To modify the ranges of all the weapons, I create my blockBehaviorConfig.xml with the following contents:
```
<BlockBehavior>
        <SalvageBeam>
                <BasicValues>
                        <Distance>0.013</Distance> <!-- 1 is equal to 100% sector radius --> <!-- timeBetweenHits = 1 / (unitSize^pow)*mult -->
                </BasicValues>
        </SalvageBeam>
        <PowerDrain>
                <BasicValues>
                        <Distance>0.027</Distance> <!-- 1 is equal to 100% sector radius --> <!-- timeBetweenHits = 1 / (unitSize^pow)*mult -->
                </BasicValues>
         </PowerDrain>
         <PowerSupply>
                <BasicValues>
                        <Distance>0.027</Distance> <!-- 1 is equal to 100% sector radius --> <!-- timeBetweenHits = 1 / (unitSize^pow)*mult -->
                </BasicValues>
        </PowerSupply>
        <ShieldDrain>
                <BasicValues>
                        <Distance>0.027</Distance> <!-- 1 is equal to 100% sector radius --> <!-- timeBetweenHits = 1 / (unitSize^pow)*mult -->
                </BasicValues>
        </ShieldDrain>
        <ShieldSupply>
                <BasicValues>
                        <Distance>0.027</Distance> <!-- 1 is equal to 100% sector radius --> <!-- timeBetweenHits = 1 / (unitSize^pow)*mult -->
                </BasicValues>
        </ShieldSupply>
        <RepairBeam>
                <BasicValues>
                        <Distance>0.014</Distance> <!-- 1 is equal to 100% sector radius --> <!-- timeBetweenHits = 1 / (unitSize^pow)*mult -->
                </BasicValues>
        </RepairBeam>
        <Cannon>
                <BasicValues>
                        <Distance>0.114</Distance> <!-- 1 is equal to 100% sector radius -->
                </BasicValues>
        </Cannon>
        <DumbMissile>
                <BasicValues>
                        <Distance>0.183</Distance> <!-- 1 is equal to 100% sector radius -->
                </BasicValues>
        </DumbMissile>
        <DamageBeam>
                <BasicValues>
                        <Distance>0.057</Distance> <!-- 1 is equal to 100% sector radius, reduced range versus other weapons to compensate for beams instant travel time -->
                </BasicValues>
        </DamageBeam>
</BlockBehavior>

```<BlockBehavior>
        <SalvageBeam>
                <BasicValues>
                        <Distance>0.013</Distance> <!-- 1 is equal to 100% sector radius --> <!-- timeBetweenHits = 1 / (unitSize^pow)*mult -->
                </BasicValues>
        </SalvageBeam>
        <PowerDrain>
                <BasicValues>
                        <Distance>0.027</Distance> <!-- 1 is equal to 100% sector radius --> <!-- timeBetweenHits = 1 / (unitSize^pow)*mult -->
                </BasicValues>
         </PowerDrain>
         <PowerSupply>
                <BasicValues>
                        <Distance>0.027</Distance> <!-- 1 is equal to 100% sector radius --> <!-- timeBetweenHits = 1 / (unitSize^pow)*mult -->
                </BasicValues>
        </PowerSupply>
        <ShieldDrain>
                <BasicValues>
                        <Distance>0.027</Distance> <!-- 1 is equal to 100% sector radius --> <!-- timeBetweenHits = 1 / (unitSize^pow)*mult -->
                </BasicValues>
        </ShieldDrain>
        <ShieldSupply>
                <BasicValues>
                        <Distance>0.027</Distance> <!-- 1 is equal to 100% sector radius --> <!-- timeBetweenHits = 1 / (unitSize^pow)*mult -->
                </BasicValues>
        </ShieldSupply>
        <RepairBeam>
                <BasicValues>
                        <Distance>0.014</Distance> <!-- 1 is equal to 100% sector radius --> <!-- timeBetweenHits = 1 / (unitSize^pow)*mult -->
                </BasicValues>
        </RepairBeam>
        <Cannon>
                <BasicValues>
                        <Distance>0.114</Distance> <!-- 1 is equal to 100% sector radius -->
                </BasicValues>
        </Cannon>
        <DumbMissile>
                <BasicValues>
                        <Distance>0.183</Distance> <!-- 1 is equal to 100% sector radius -->
                </BasicValues>
        </DumbMissile>
        <DamageBeam>
                <BasicValues>
                        <Distance>0.057</Distance> <!-- 1 is equal to 100% sector radius, reduced range versus other weapons to compensate for beams instant travel time -->
                </BasicValues>
        </DamageBeam>
</BlockBehavior>

```
If the format of this file seems archaic, you may wish to read up on how xml files are structured. Then this might make more sense.

Once this is complete. Be sure the ConfigSet plugin is loaded (use the !plugin command ingame). Then restart StarMade and stard by running `sudo service stard restart`.