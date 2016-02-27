# Gatling project structure

This post will describe what is what in Gatling project structure.


![Gatling maven project structure](https://github.com/peterszatmary/just-like-that/blob/master/imgs/gatling-maven-demo/maven-gatling-demo-structure.png)


## File src/test/scala/Engine.scala

Run all tests but it needs your prompts. I find this not so cool for automatic builds. And if you need automatic way to run tests you can delete it.


## File src/test/scala/Recorder.scala

After run this Test the Recorder opens. Recorder records your playing with application and can automatically generate gatling tests for you.

## File src/test/scala/IDEPathHelper.scala

Its just helper for Recorder ... You need it :)

## File src/test/resources/recorder.conf

With this file you can configure behaviour of Recorder. 

## File src/test/resources/gatling.conf

With this file you can configure behaviour of whole Gatling, that means for all Gatling tests. 


File BasicSimulation.scala

is first hello world Gatling test.
