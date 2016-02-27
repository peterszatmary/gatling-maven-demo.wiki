# Gatling and new Maven project

You can avoid this tutorial if you need just  run source from this repository.

If you would like your own new project than after [first steps](https://github.com/peterszatmary/gatling-maven-demo/wiki/Gatling-prerequisites-for-start) you have two posibilities one with Maven (is easier) and manual (am not describing it because we have Maven here).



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

than

```shell
Choose io.gatling.highcharts:gatling-highcharts-maven-archetype version: 
1: 2.0.0-RC1
2: 2.0.0-RC2
3: 2.0.0-RC3
4: 2.0.0-RC4
5: 2.0.0-RC5
6: 2.0.0-RC6
7: 2.0.0
8: 2.1.0
9: 2.1.1
10: 2.1.2
11: 2.1.5
12: 2.1.6
13: 2.1.7
14: 2.2.0-M2
Choose a number: 14: 
```

I choose ```13```

Next steps are just about groupId and artifactId and package that means standard maven informations.

```shell
Confirm properties configuration:
groupId: gatling.maven.demo
artifactId: gatling-maven-demo
version: 1.0-SNAPSHOT
package: jar
Y: Y
```

After build success you will have gatling [project structure](https://github.com/peterszatmary/gatling-maven-demo/wiki/Gatling-project-structure).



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

Yes we can also run _src/test/scala/Engine_ but it needs your prompts. I find this not so cool for automatic builds. 