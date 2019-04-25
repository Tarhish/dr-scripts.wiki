### Understanding Lich

Note, this guide assumes you're somewhat familiar with DR -- well enough to play without the aid of a script.

Lich is a system that can help run and train your characters, and consists of many scripts that can be made to work together, or just used individually as they become needed. Many of these scripts use a file called a YAML to get information on your character's gear, settings, and hunting-information. If you're looking for samples to base your YAML off of, check in your Lich profiles folder, and also peruse the guides starting [HERE](https://github.com/rpherbig/dr-scripts/wiki/YAML-Basics%3A-Intro).  If you're comfortable with creating your own YAMLs, grab a sample from the profiles folder and get started, however it's highly advised that you start small and work on using individual scripts until you get the hang of it.  This will reduce the number of errors you run into and make learning the basics far easier.

In the end, you'll be making little changes for a long time.  It's not going to run exactly the way you want it to right away, but you should also start being able to accomplish things right now.  Perhaps you'll start by diving into ;training-manager or perhaps you set your sights more simply and you just want it to do a Thievery run with ;steal.  Or maybe you'll just add footwear: boots so ;go2 knows what shoes to remove when skating the ice road to Hibarnhvidar.  As long as you keep at it you'll get to where you want to be.

## The Big Scripts

An important thing to remember about lich scripts is that almost all of them can be run on their own!  While ;crossing-training may run ;attunement as part of its training routine, you can run ;attunement on its own if you want to test its behavior.  So if you want to test shaping workorders, just run ;workorders shaping.  If you want to make sure your combat is set up alright you can just walk to a hunting area and start ;combat-trainer.  When you're done with a script, ;kill it, and you can start on other things.

##Training Manager
;training-manager runs everything.  It alternates between training in town and hunting, and as a result uses just about every relevant script and every relevant setting.  It's probably a good idea to start smaller.

##Combat Trainer
;combat-trainer fights.  It fights in the room you start it in, and it'll keep fighting until you kill it or something goes very wrong.  If you want to check to see if you're set up right for combat, go into a fairly safe hunting area and run ;combat-trainer.

##Crossing Training
Despite the name, ;crossing-training will do town training in whatever town you have set as your hometown in your YAML. 




### YAML Format
YAML files begin with the document header: \-\-\- (three dashes, no spaces, on their own line).

YAML uses whitespace (spaces, not tabs!) indentation to denote structure. Structural information in YAML files is case-sensitive. Comments begin with #. A list element begins with a - and space: `- something` is an element named 'something' that is part of a list.

Example: 

    # hunting zone information
    hunting_info:
    - :zone: rats
      args:
      - d0
      - r3
      :duration: 60

`# hunting zone information` - A comment. Comments are ignored by the YAML parser. They can be used to explain a particular line or separate your document into sections.

`hunting_info:` - The start of a section called "hunting_info". Note that "hunting_info" is not the same as "Hunting info" or "Hunting_Info"!

`- :zone: rats` - Indicates that the zone we wish to hunt in is named "rats"

`  args:` - Note the two spaces used for indentation. This means this "args" section modifies the `- :zone: rats` section. What follows will be a list of "args", or arguments.

`  - d0` - d0 means "dance threshold of 0". This means "dance with zero creatures". Or, "kill everything". For comparison, 
`  - d1` would mean "dance threshold of 1", meaning "dance with one creature" or "kill everything until one remains". `  - d4` would mean "kill everything until 5 remain", but since you can only have 4 engaged creatures you would never attack 
(useful for Empaths)

`  - r3` - r3 means "retreat threshold of 3". This means "retreat when three creatures are in the room". This will utilize ranged and/or spells while remaining in missile range.

`  :duration: 60` - How long, in minutes, you wish to hunt.

Breaking down a YAML into sections often makes handling the information more manageable.

**Any attribute left blank or removed entirely will default to false or off or whatever is contextually sensible.**

### YAML Strings and Values
How would I know what is a valid `:zone:` for `hunting_info`? How would I know that `d#` means dance threshold, or that such a thing even exists?

Most systems are documented in a manner that allows a user to find his or her own answers. With dr-scripts and Lich for DragonRealms, most information can be found in pre-existing YAML files under your Lich install profile directory. Viewing any of these files should provide meaningful information to help build out your own YAMLs. A brief list of useful YAMLs follows.

`lich/data/base-hunting.yaml` - There are two main sections in this file: `escort_zones` and `hunting_zones`. Ignore `escort_zones` for the moment. Under `hunting_zones` you will find a series of entries labeled by each zone name, followed by a list of rooms using the dash-space format. For example, to set your YAML to hunt in louts, set  `:zone: louts`. The scripts will use the listed numbers (which are room numbers) to move you to your hunting area.

`lich/data/base-spells.yaml` - This file lists all supported prep and cast messaging, as well as khri, rituals, and other forms of magic. Note that you can edit your copy of these files if you feel a message is missing. Please file an issue with any missing messages, however, so that everyone can use your changes!

`lich/profiles/base.yaml` - This document lists nearly all supported values for a YAML. Browsing `base.yaml` will provide useful examples of how a YAML should be setup, and what can be added or changed. 

Individual script documentation exists at the [Lich script repository](https://elanthipedia.play.net/Lich_script_repository) on Elanthipedia. Simply expand a particular script's section to see detailed (in progress) documentation. In our example so far, documentation for dance and retreat thresholds will be under `combat-trainer`.

### YAML Inheritance
You may notice that the provided [guild example YAMLs](https://github.com/rpherbig/dr-scripts/wiki/First-Time-Setup) (see section 5) do not include every value that is listed in `base.yaml`. Only values you want to change should be included in your Character-setup.yaml. For example, in base.yaml `stop_pick_on_mindlock` is set to true. If you want your character to simply pick through all boxes in your possession, in your Character-setup.yaml you would change that to `stop_pick_on_mindlock: false`. Again, only values you wish to change should be detailed in your character-specific YAML.

### Putting It All Together
If you took the time to browse the [Lich script repository](https://elanthipedia.play.net/Lich_script_repository) and expanded a few script sections (e.g., combat-trainer, crossing-training, crossing-repair) you might notice that the script-specific arguments appear in YAML files. This point is key:

**Your YAML stores all settings for all scripts used by Lich.**

So while a complete YAML might seem overwhelming, it is merely a collection of much smaller sections.

[Continue to part 2](https://github.com/rpherbig/dr-scripts/wiki/YAML-Basics:-Part-2---Creating-Your-Own-YAML)