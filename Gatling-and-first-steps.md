# Gatling and first steps

You can find here pre-steps for starting to write Gatling tests. 
Tutorial is written for Intelijj Idea version 15.

You may do next steps

- install Scala plugin
- download and setup Scala SDK (latest 2.11.7)

After that you have two posibilities (not necessary if you follow sources from this repository)

- create basic maven project (maven-archetype-quickstart)
- create scala directory for Gatling tests
- add other stuffs to project (conf files ...)

or 

- create Gatling maven project (gatling-highcharts-maven-archetype)

Finally

- run Gatling with Maven



## Setting up your IDE


### Scala plugin

first install Scala plugin for turning your IDE to Scala development environment.

![Scala plugin](https://github.com/peterszatmary/just-like-that/blob/master/imgs/gatling-maven-demo/scala-plugin.png)




### Scala SDK 
we have Java project with Maven. Gatling is actually written in Scala. So we need download and setup Scala SDK.


![Ivy and scala sdk](https://github.com/peterszatmary/just-like-that/blob/master/imgs/gatling-maven-demo/scala-setup.png)

![downloading scala sdk](https://github.com/peterszatmary/just-like-that/blob/master/imgs/gatling-maven-demo/scala-setup-2.png)


You can check if everything  is ok  with your Scala SDK setup  

![check if everything is ok with scala sdk](https://github.com/peterszatmary/just-like-that/blob/master/imgs/gatling-maven-demo/scala-sdk-is-ok.png)


### New maven project

If you have already Scala plugin and Scala SDK in your Intelijj Idea you can create basic maven project (**maven-archetype-quickstart**). This step is not necessary if you trying to run project from this repository.


### Scala directory for tests

you need to create **scala** directory (on same hierarchy level like your java directory) and put here all Gatling tests. This step is not necessary if you trying to run project from this repository.

![Structure of project](https://github.com/peterszatmary/just-like-that/blob/master/imgs/gatling-maven-demo/structure.png)


## First maven run 

Because of bounding Gatling to execution phase (see **pom.xml**) you can run all test with just simple (at least) 

```shell
mvn verify
```

or

```shell
mvn install
```

or 
```shell
mvn gatling:execute
```



