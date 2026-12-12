# Frame Window Counter

Minden ugrásnál (kattintásnál) kiszámolja, hány frame-en belül lehetett volna kattintani halál nélkül
(frame window: 1 = frame perfect, 10 = bőven van hely). A bal oldali lista azt számolja, hány ugrásod
esett az 1, 2, 3, 4, 5-6, 7-8, 9-10 frame-es ablakba.

A szám NEM a kattintási sebességed, hanem a pálya szigorúsága: a mod a pályát az aktuális állapotból
újraszimulálja korábbi/későbbi kattintási időkkel, és megnézi, melyik még túlélhető.

## Build
`geode build`, vagy GitHubra feltöltve: Actions -> "Build Geode Mod" -> Run workflow, majd az artifactból a .geode.
