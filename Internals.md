ScalaZen IDE is build on top of [NW.js](http://nwjs.io/), the IDE comunicates with [ENSIME](http://ensime.github.io/) which provides code completion, compilation, error hints, etc.

![Server-IDE](http://i.imgur.com/od7seL6.png)  
  
In order to show awesome graphics in your browser we must compile Scala code to Javascript and WebGL, in order to do that we use [ScalaJS](http://www.scala-js.org/), we also use our own library strongly inspired by Processing, but in order to now re-invent the wheel it's based on [ThreeJS](http://threejs.org)

![Compilation](http://i.imgur.com/Pmqe97f.png)  