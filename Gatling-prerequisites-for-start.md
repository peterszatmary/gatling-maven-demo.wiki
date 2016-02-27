# Gatling prerequisites for start

You can find here prerequisites for starting to write Gatling tests. 
Tutorial is written for Intelijj Idea version 15.

You could do next steps

- install Scala plugin
- download and setup Scala SDK (latest 2.11.7) with Maven or manually


If you would like to create your own project follow please [Gatling and new Maven project](https://github.com/peterszatmary/gatling-maven-demo/wiki/Gatling-and-Maven-new-project). If you try to run project from this repository ([gatling-maven-demo](https://github.com/peterszatmary/gatling-maven-demo)) than after these 2 steps just clone the project in standard way.

```shell
git clone https://github.com/peterszatmary/gatling-maven-demo.wiki.git
```



## Setting up your IDE


### Scala plugin

first install Scala plugin for turning your IDE to Scala development environment.

![Scala plugin](https://github.com/peterszatmary/just-like-that/blob/master/imgs/gatling-maven-demo/scala-plugin.png)




### Scala SDK 

we have Java project with Maven. Gatling is actually written in Scala. So we need download and setup Scala SDK.
We can do it manually (not described here) or with Maven. With maven add just next dependency 

```xml
<dependency>
      <groupId>org.scala-lang</groupId>
      <artifactId>scala-library</artifactId>
      <version>${scala.version}</version>
</dependency>
```

You can find whole [pom.xml here](https://github.com/peterszatmary/gatling-maven-demo/blob/master/pom.xml).


## Whats next ?

If you would like to create your own project follow please [Gatling and new Maven project](https://github.com/peterszatmary/gatling-maven-demo/wiki/Gatling-and-Maven-new-project). If you try to run project from this repository ([gatling-maven-demo](https://github.com/peterszatmary/gatling-maven-demo)) than after 2 steps described above clone the project in standard way.

```shell
git clone https://github.com/peterszatmary/gatling-maven-demo.wiki.git
```

