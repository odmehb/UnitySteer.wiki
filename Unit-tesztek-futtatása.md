Az eredeti project unity-vel nem futtatható, ezért az alábbi példaprogramhoz(https://github.com/ricardojmendez/UnitySteerExamples) hasonlóan átalakítottam a file struktúrát.

![az új file struktúra](http://i.imgur.com/Rh11m9M.png)

Az eredeti fájlok átkerültek az Assets/UnitySteer mappába, létrehoztam és beállítottam a .gitmodules file-t.

![.gitmodules](http://i.imgur.com/oD8KbUf.png)

Mivel a projektben lévő osztályok nagy része használja a UnityEngine namespace-t, ezért a "Unity Test Tools" nevű, unity által biztosított assetet(https://www.assetstore.unity3d.com/en/#!/content/13802) letöltöttem.
Unity editort megnyitva a Window/Editor Test Runner-t kiválasztva hozzáférünk az alábbi felülethez:

![Editor test runner window](http://i.imgur.com/6e5G1n9.png)

Itt tudjuk futtatni a teszteket manuálisan, de ha a jobb felső sarokban lévő ikonra kattintunk a felugró menüben a "Run on recompilation"-t kiválasztva beállíthatjuk, hogy automatikusan lefussanak.

![](http://i.imgur.com/8WxSYBM.png)