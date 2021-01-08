# PlayFlipbookAnimation
Plays Aniamtion
## Info
File - `Plugins/RPGCore/Source/RPGCore/Public/RPGCharacterBase.h`
Class - `RPGCharacterBase`

### Input 
* Animation (`UPaperFlipbook*`) - Animation to play
* TopPriority (`bool`) - Can this animation be overriden(by attack, dodgeroll etc.) animations. Use when need this animation to play instead of default one

### Output
* Return Value (`bool`) - True if started to play animation false otherwise
* length (`float`) - Length of animation

## Notes
Used to play animation in player once(no looping)

## Usage

### C++
`virtual bool PlayFlipbookAnimation(UPaperFlipbook*Animation,bool bTopPriority,float &length);`

### Blueprint
![PlayFlipbookAnimation](https://github.com/CreativeMetalCat/Pictures/blob/main/playanim.png)

### Blueprint Macro
Note: Macro is to be used only in `Event Graph`
![PlayFlipbookAnimation](https://github.com/CreativeMetalCat/Pictures/blob/main/playanim_time.png)