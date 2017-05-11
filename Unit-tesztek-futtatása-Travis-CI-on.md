Létrehoztam egy új shell scriptet a .deploy/travis mappában run_unit_tests.sh néven, amiben ha még nincs feltelepítve a unity akkor a "sh ./.deploy/travis/unity_install.sh" scriptet lefuttatva(már benne volt a projectben) feltelepítem.
A https://docs.unity3d.com/Manual/testing-editortestsrunner.html oldal alapján a "Unity.exe -batchmode -nographics -runEditorTests -projectPath D:\DevEnv\IET\UnitySteer -editorTestsResultFile C:\temp\results.xml" parancsal windowson cmd-ből le tudjuk futtatni a teszteket.

![](http://i.imgur.com/VkNxUtK.png)

A részletes eredményeket a results.xml file-ben tudjkuk megnézni:

![](http://i.imgur.com/kEaq7KA.png)

Mivel a travis virtuális gépen OSX-fut, a "Unity.exe"-t le kellett cserélni "/Applications/Unity/Unity.app/Contents/MacOS/Unity"-re.
a run_unit_tests.sh:

![run_unit_tests.sh](http://i.imgur.com/W9gNnfV.png)

módosítottam a .travis.yml file-t, hogy hívja meg az újonnan létrehozott scriptünket:

![](http://i.imgur.com/vusc7D1.png)