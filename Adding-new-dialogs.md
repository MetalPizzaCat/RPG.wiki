# Adding new dialogs
Dialogs are stored in files that do not depend on [Actors](https://docs.unrealengine.com/en-US/API/Runtime/Engine/GameFramework/AActor/index.html) that use them
## Creating new dialog
Creatin new dialog files is very easy. Process is same as for every other thing in Unreal
### Note
Please name your files like that  -> `D_<dialogname>`
### Image
![CreatingDialogFile](https://github.com/CreativeMetalCat/Pictures/blob/main/CreatingDialogFile.png)
## Designing the dialog
### Note
For thebest explanation of basics of this system read [Plugin's Documentation](https://docs.google.com/document/d/1qw06osFKccB5mjqe_e7QvWssXS1U14wPRQkWPBWzTHE/edit). Please read it before continuing
### Note
Dialog Events And Conditions might need datatable row as  input. And while unreal will accept any table, please use only thsoe that *actually* store needed data
![TableNote](https://github.com/CreativeMetalCat/Pictures/blob/main/DialogTableNote.png)
### Giving Quests
If you want player to receive quest during dialog add dialog event `GiveQuest` and set what quest you want to give. Amount of quests that you can give is not limited
![GivingQuests](https://github.com/CreativeMetalCat/Pictures/blob/main/DialogGivingQuests.png)
### Making sure player didn't complete/got this quest already
You wouldn't want to ask player if they want to start a quest,If player has already started thet quest. So Dialog Conditions`DC_HasQuest` and `DC_CompletedQuest` should be used
![DoesPlayerHaveQuest](https://github.com/CreativeMetalCat/Pictures/blob/main/Screenshot_1071.png)
## How to test the dialog
Currently the characters themselves can not start a dialog. So use `BP_DialogTestDudue`
### How to change `BP_DialogTestDudue`'s dialog
![SettingTheDialog](https://github.com/CreativeMetalCat/Pictures/blob/main/TestingDialogs.png)
## There are more Dialog Events and Condtions, But they are not explained here - What to do
This page only covers *the very basics* of creating the dialog - Everything else will be explained it additional documentation pages