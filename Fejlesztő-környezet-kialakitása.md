Telepitettem a Visual Studiohoz a Git hub plugint, mert alapból nem támogatja a git hub projecteket, de ez sajnos vak vágány volt, mert a VS solution based megoldásokat támogat, viszont ehez a projecthez nem tartozik solution file (*.sln). Ezért stratégiát váltottam, és inkább a Visual Studio Code-ot vettem használatba.

A Visual Studio Code by-design támogatta a git-et igy elég egyszerű dolgom volt A Clone Git repository… linkre kattintva az URL megadása után már készen is állt a környezet a munkára. A klónozási folyamatban 2 adatot kellett megadni:

* A repository forrása: https://github.com/odmehb/UnitySteer.git
* A local folder, ahova klónozza a repository-t

![Elölnézet](http://imgur.com/F0k6XZl.png)