A Unity Test Tools segítségével lehetőségünk van integrációs tesztek elvégzésére is. A Unity editoron belül a "Unity test tools/integration test runner" felületen a "Create"-re kattintva tudunk új tesztet létrehozni. Teszt futtatásakor az ilyenkor létrejövő GameObject által meghatározott részfában lévő entitások bekapcsolódnak. A teszt eredményességét a "CallTesting" komponens segítségével tudjuk le ellenőrizni, jelen esetben sikeres a teszt ha meghívódik az OnTriggerEnter2D metódus.

![CallTestng component](http://i.imgur.com/sh3PshR.png)

A tesztünk GameObject hierarchiája: 

A Pursuer-hez hozzáadtam az AutonomousVehicle2D és SteerForPursuit2D komponenseket és megfelelően beállítottam, így a targetet "üldözi".

![](http://i.imgur.com/8Or2mr9.png)

Hozzáadtam még egy RigidBody2D-t és egy CircelCollider2D-t, hogy az ütközés detektálás működjön.

A "Run All"-ra kattintva elindul a teszt környezetünk, a Pursuer oda megy a target-hez, a test sikeresen lefut:

![](http://i.imgur.com/WLBhMud.png)
