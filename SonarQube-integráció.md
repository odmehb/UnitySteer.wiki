A célom az, hogy Continous Code Quality as a Service-ként fusson, tehát ne kelljen letöltenem a SonatQubeot és on-premise alkalmazásként futtatnom.

Először authorizáltam magam a SonarCube.com-on a github felhasználói fiókom segítségével. Ezt követően létre kellett hoznom egy Token-t, amit majd a CI build konfigurációjában megadok.

A következő screen shoton a token biztonsági okokból nem látszik:

![Elölnézet](http://imgur.com/hao35eT.png)

Megtudhattam továbbá az Organizations fülön, hogy megfelelően sikerült az összeköttetés a GitHub és a SonarQube közt, hiszen látszik az organization, ami a githubon létrejött:

![Elölnézet](http://imgur.com/rxBi391.png)

Elöször titkositanom kellett a tokent biztonsági okokból. Ehez a travis egy Ruby programot adott ki, szóval szükségem volt a ruby-ra hogy a gem-mel telepithessem a travis-t. Mivel Windows gépen dolgozom, innen tudtam leszedni a ruby-t: http://rubyinstaller.org/downloads/

Miután sikeresen telepitettem, a gem-et felhasználva telepitettem a travis-t:

![Elölnézet](http://imgur.com/g2EvQyM.png)

Ezt követően a 
**_travis encrypt SOMEVAR=”secret” –add _**
paranccsal hozzáadtam a .yml file-hoz a megfelelő secretet.
Az organization-t kimásoltam a SonarQube megfelelő oldaláról(fentebb irtam már róla), majd elkészitettem a végleges travis.yml file-t:

![Elölnézet](http://imgur.com/Z8vPGPi.png)
