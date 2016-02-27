# Gatling and new Maven project

You can avoid this tutorial if you need just  run source from this repository.

If you would like your own new project than after [first steps](https://github.com/peterszatmary/gatling-maven-demo/wiki/Gatling-prerequisites-for-start) you have two posibilities one with Maven (is easier) and manuall.

Manually 

- create basic maven project (maven-archetype-quickstart)
- create scala directory for Gatling tests
- add other stuffs to project (conf files ...)

or 

- create Gatling maven project (gatling-highcharts-maven-archetype)

Finally

- run Gatling with Maven


## Creating project with Gatling maven archetype 

just run 

```shell
mvn archetype:generate
```

than type

```shell
gatling
```

After that you can see

```shell
1: remote -> io.gatling.highcharts:gatling-highcharts-maven-archetype (gatling-highcharts-maven-archetype)
Choose a number or apply filter (format: [groupId:]artifactId, case sensitive contains): 
```

type ```1```

Next steps are just about groupId and artifactId and package that means standard maven informations.

After build success you will have something like this 

![Structure of project](https://github.com/peterszatmary/just-like-that/blob/master/imgs/gatling-maven-demo/maven-gatling-demo-structure.png)

## Creating project with quickstart maven archetype 

If you have already Scala plugin and Scala SDK in your Intelijj Idea you can create basic maven project (**maven-archetype-quickstart**). This step is not necessary if you trying to run project from this repository.


### Scala directory for tests

you need to create **scala** directory (on same hierarchy level like your java directory) and put here all Gatling tests. This step is not necessary if you trying to run project from this repository.

![Structure of project](https://github.com/peterszatmary/just-like-that/blob/master/imgs/gatling-maven-demo/maven-gatling-demo-structure.png)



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