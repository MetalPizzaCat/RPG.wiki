# PlayFlipbookAnimation
Plays Aniamtion
## Info
File - `Plugins/RPGCore/Source/RPGCore/Public/RPGCharacterBase.h`
Class - `RPGCharacterBase`

### Input 
* Animation (`UPaperFlipbook*`) - Animation to play

### Output
* Return Value (`bool`) - True if started to play animation false otherwise
* length (`float`) - Length of animation

## Notes
Used to play animation in player once(no looping)

## Usage

### C++
`virtual bool PlayFlipbookAnimation(UPaperFlipbook*Animation,float &length);`

### Blueprint
![PlayFlipbookAnimation](https://github.com/CreativeMetalCat/Pictures/blob/main/playanim.png)