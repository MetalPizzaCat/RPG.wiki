# PlaySoundWithCaptions
Plays sound using default Play Sound but allows to add captions
## Info
File - `Plugins/RPGCore/Source/RPGCore/Public/Audio/AudioCaptionFunctionLibrary.h`

Class - `UAudioCaptionFunctionLibrary`

### Input
* Player ([AActor](https://docs.unrealengine.com/en-US/API/Runtime/Engine/GameFramework/AActor/index.html)) - Class that is responsible for handling the displaying of the captions. **MUST** implement `IAccessibilityInterface`
* Sound ( [USoundBase](https://docs.unrealengine.com/en-US/API/Runtime/Engine/Sound/USoundBase/index.html)) - Sound to play
* Info ( `FAudioInfo` ) - 
* Location ( [FVector](https://docs.unrealengine.com/en-US/API/Runtime/Core/Math/FVector/index.html) ) - Where to play the sound
* Rotation ([FRotator](https://docs.unrealengine.com/en-US/API/Runtime/Core/Math/FRotator/index.html) ) - Rotation of the sound
* VolumeMultiplier ( `float`) - How loud is the sound
* PitchMultiplier (`float`)  - Pitch of the sound
* StartTime (`float`) - start position
* AttenuationSettings ( [USoundAttenuation](https://docs.unrealengine.com/en-US/API/Runtime/Engine/Sound/USoundAttenuation/index.html) ) Sound Attenuation
* ConcurrencySettings ( [ USoundConcurrency](https://docs.unrealengine.com/en-US/API/Runtime/Engine/Sound/USoundConcurrency/index.html) ) Sound Concurrency

### Output
This function doesn't have an output

## Usage And Decalration
### Blueprint
![Old vs New in blueprint](https://github.com/CreativeMetalCat/Pictures/blob/main/Screenshot_1532.png)
### C++
```c++ 
static void PlaySoundWithCaption(AActor* player, USoundBase* Sound, FAudioInfo info,FVector Location, FRotator Rotation,   float VolumeMultiplier = 1.f, float PitchMultiplier= 1.f, float StartTime= 0.f,class USoundAttenuation* AttenuationSettings = nullptr, USoundConcurrency* ConcurrencySettings = nullptr);
```

## Example 
### C++
This example uses APlayerBase::Die()
```c++
void APlayerBase::Die_Implementation()
{
	if(DeathSound != nullptr)//check validity of the sound before playing
	{
		//Create caption info
		FAudioInfo info = FAudioInfo();
		info.bIsDirectional = false;
		info.SoundName = "Player dies";
		info.SoundLength = DeathSound->Duration;
		
		UAudioCaptionFunctionLibrary::PlaySoundWithCaption(this,DeathSound,info,GetActorLocation(),GetActorRotation());
	}
}
```
### Blueprint
![Old vs New in blueprint](https://github.com/CreativeMetalCat/Pictures/blob/main/Screenshot_1532.png)