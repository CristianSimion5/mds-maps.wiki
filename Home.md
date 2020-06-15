Aici voi enumera părțile din procesul de dezvoltare software:
* User stories, backlog creation: [[User Stories|User Stories]], Backlog-ul se poate vedea [aici](https://github.com/CristianSimion5/mds-maps/projects/2).
* UML: [Poza](https://github.com/CristianSimion5/mds-maps/blob/master/mind-your-way-uml.png), sau [varianta din diagrams](https://drive.google.com/file/d/14T0iBleBlHuXrlyOudbSN2UfAJ4ztrt8/view?usp=sharing) (necesită conectare cu Google Drive).
* Source control: tot proiectul se află pe github, commit-urile și branch-urile se pot vedea pe [pagina principală](https://github.com/CristianSimion5/mds-maps).
* Teste Automate: în [folder-ul de teste](https://github.com/CristianSimion5/mds-maps/tree/master/MindYourWay/app/src/test/java/com/example/mindyourway) definit de Android Studio.
* Bug reporting: issue-urile [#21](https://github.com/CristianSimion5/mds-maps/issues/21) și [#31](https://github.com/CristianSimion5/mds-maps/issues/31).
* Folosirea unui Build Tool: am folosit [Gradle](https://gradle.org/) din cadrul Android Studio.
* Refactoring, Code Standards: pentru Refactoring: în [acest commit](https://github.com/CristianSimion5/mds-maps/commit/6e3ce7b4d5e83f28381d42f650cf65c11baab5d5) s-a creat o clasă de bază din care au fost extinse regiunile din București. Noua clasă a fost creată pentru că regiunile aveau mult cod comun. Pentru Code Standards am urmat [ghidul de la Google](https://google.github.io/styleguide/javaguide.html) (cu anumite modificări).
* Design Patterns: Aplicațiile Android sunt strâns legate de pattern-ul "Model-View-Controller". În cazul nostru am avut:
    * Model - Clasa User
    * View - Layout-ul Aplicației
    * Control - Activitățile Aplicației