## How to *properly* install the project

Due to the fact that different developers will do different things at the same time it was decided to create github repo.

Right now if there is any change to code you will  need to redownload the *whole* project  to avoid that use Github Desktop

## What do you need
1)Visual studio 

1.1) You need to have visual studio installed. (You only need c++ related stuff in it)

1.2) To ensure you have everything use config file provided below(import it)

2) Unreal Engine - Current Version is Unreal 4.26

3) Github Desktop <- simplest solution

## What to do

1)Install visual studio

1.1)Import config file `metalcat.vsconfig`

2) Install github desktop

2.1) Open it 

2.2) Click `File->Clone Repository->URL` and paste https://github.com/CreativeMetalCat/RPG.git there

**Important step**

3) Open `RPG.uproject `with notepad(the one with blue icon) and remove  `{ "Name": "RiderLink", "Enabled": true}, from it`

4)Install plugins

4.0) Download plugins https://github.com/CreativeMetalCat/RPG/releases/download/plugins-1/Plugins.zip

4.1) Open `Plugins` folder

4.2) Remove all plugins except RPGCore
![remove plugins](https://github.com/CreativeMetalCat/Pictures/blob/main/unreal4.26tut.png)

4.3)Extract plugins in that folder
![extract plugins](https://github.com/CreativeMetalCat/Pictures/blob/main/unreal4.26tut1.png)

***Step 5 is only if you had this project downloaded before 4.26 migration***

5)Update project

5.1)Open Unreal 4.26

5.2)Find project in suggested list

5.2.1) If you can not find it - click `More` 

5.2.2) If you still can not find it - click browse - and find the .uproject file of the project

5.3) Click on the project

5.4) Click `Open Project`

5.5) `Convert Project` Window will pop-up

5.6) Click `More Options`
![Convert Project](https://github.com/CreativeMetalCat/Pictures/blob/main/unreal4.26tut2.png)

5.7) Click `Convert-in-place`
![Convert Project](https://github.com/CreativeMetalCat/Pictures/blob/main/unreal4.26tut3.png)

6)Open project in visual studio and click `Build Solution`

## Afterwards  

1)Never post directly to `master` branch, create your own

2)If you want to download all changes made to repo click `fetch`or `pull`