A programok készítésekor szükséges a tesztek futtatása, és azok nyilvántartása.
Tesztek írása közben nem árt belegondolni, hogy minden lehetséges kimenetelt figyelembe vettünk-e, ami elő tud fordulni, és a program megfelelően fut-e. Azal, hogy megvizsgáljuk, hogy hány százalékát vettük figyelembe a tesztek lehetséges kiementelének, kódlefedettségnek (Code Coverage) nevezük.
Ennek vizsgálatára több, jobbnál jobb program létezik.

Sajnálatos módon nem sikerült olyan programot találni, amia konkrét Unity fedést vizsgálja, ezért ennek csak egy részét, a C# fedést  tudjuk tesztelni.
(Ezen programok a Unity könyvtárat nem használhatkák ezért nem tudják futtatni az ilyen NUnit teszteket)

Végül a JetBrains által gyártott dotCover programot használtuk, ami a .Net programokat, C++, c# nyelvet tesztelhetünk.

A dotCover telepítése után a VisualStudio-ba integrálódik, és ezzel új panelekhez férhetünk hozzá.
A program automatikusan megjeleníti a tesztek fedését és az együttes százalékot.

![Elölnézet](http://i.imgur.com/C4ZJ5av.png)

![Elölnézet](http://i.imgur.com/bsq9iWC.png)