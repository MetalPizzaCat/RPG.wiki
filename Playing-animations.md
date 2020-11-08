# Playing animations
If you want to play animation such as death, interaction etc.you can use PlayAnimation nodes

## Play Animation

![PlayAnimation](https://github.com/CreativeMetalCat/Pictures/blob/main/playanim_time.png)
### Note
This function will only work in the `EvenGraph` and **will not** work in functions

### How to use
If animation is valid node will play animation and go to `Success` output and once animation is done to `Completed` output

If not it will go to `Fail` output and never hit `Completed` output

## Play Flipbook Animation
![PlayFlipbookAnimation](https://github.com/CreativeMetalCat/Pictures/blob/main/playanim.png)
### Note
This function can be used *anywhere* in character blueprint

### How to use 
If animation is valid it will play animation and return `true` and it's `length`

If not it will return `false`
