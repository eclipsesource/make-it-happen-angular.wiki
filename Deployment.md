For more info on how to build this app, see [this article](https://alligator.io/angular/deploying-angular-app-github-pages/)

Until issue #9 is resolved, we hence have to build with

`ng build --prod --aot=false --build-optimizer=false --base-href "/make-it-happen-angular/"`