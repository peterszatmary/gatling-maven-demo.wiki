# Gatling project structure

This post will describe what is what in Gatling project structure.


![Gatling maven project structure](https://github.com/peterszatmary/just-like-that/blob/master/imgs/gatling-maven-demo/maven-gatling-demo-structure.png)


What is nice with this project that we are trying to use Gatling that is actually scala project and write with Scala Gatling DSL performance tests for Java project. Its not big surprise that is very easy use Scala with Java.

## File src/test/scala/Engine.scala

Run all tests but it needs your prompts. I find this not so cool for automatic builds. And if you need automatic way to run tests you can delete it.


## File src/test/scala/Recorder.scala

After run this Test the Recorder opens. Recorder records your playing with application and can automatically generate gatling tests for you.

![Gatling recorder](https://github.com/peterszatmary/just-like-that/blob/master/imgs/gatling-maven-demo/recorder.png)

## File src/test/scala/IDEPathHelper.scala

Its just helper for Recorder ... You need it :)

## File src/test/resources/recorder.conf

With this file you can configure behaviour of Recorder. 

## File src/test/resources/gatling.conf

With this file you can configure behaviour of whole Gatling, that means for all Gatling tests. 


## File BasicSimulation.scala

is first hello world Gatling test.

## File src/test/resources/logback.xml

Gatling uses for logging [logback](http://logback.qos.ch/manual/introduction.html) framework. Log file is created in **target/results/gatling/.../simulation.log** file.

For example 

```shell
maven.gatling.demo.BasicSimulation	0	RUN	1456585038925	o	2.0
Scenario Name	6672243150611002918-0	USER	START	1456585038966	0
Scenario Name	6672243150611002918-0	REQUEST		request_1	1456585039028	1456585039133	1456585039174	1456585039174	OK	 
Scenario Name	6672243150611002918-0	REQUEST		request_1 Redirect 1	1456585039200	1456585039241	1456585039299	1456585039299	OK	 
Scenario Name	6672243150611002918-0	REQUEST		request_2	1456585046314	1456585046351	1456585046501	1456585046501	OK	 
```

You can configure logging with **logback.xml** (for changing logging message format, changing logging level ...).