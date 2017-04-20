A kommunikációhoz Slack-et használunk.
Ez nem csak a csapatként való kommunikációt támogatja maradéktalanul, de erősen támogatott a legtöbb Continous Integration pipeline által, igy akár a checkout akár a build sikeressége üzenetként jelenhet meg a chaten, ami hasznos lehet a csapat összes tagjának, mert folyamatosan nyomon tudja követni a munka folyamatát

A Travis CI-t összekötöttem tehát a slackkel. A kollaborációs megoldás mind push, mind pedig pull módon is múködhet attól függően, hogy privát, vagy publikus-e a repository.

Elkészitettem egy channel, ami kölün a buildek kimenetelére less fenn tartva:

![Elölnézet](http://imgur.com/2SsR2DG.png)

Ezt követően pedig hozzá kötöttem a Travis CI-t:

![Elölnézet](http://imgur.com/SFSYgaC.png)

Ez után már csak a travis.yml file-t kellett kiegésziteni a megfelelő beállitással, hogy a build esetén triggereljen a webhook.

![Elölnézet](http://imgur.com/TRlI9kt.png)


Lefuttattam a buildet, és sikeres volt a teszt. A chat ablakban megjelent az új üzenet a builddel:

![Elölnézet](http://imgur.com/HGfKiiB.png)