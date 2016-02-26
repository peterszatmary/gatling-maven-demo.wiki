# Developing with Gatling and first steps


## Setting up your IDE


Tutorial is written for Intelijj Idea version 15.


You can find here pre-steps for starting to write Gatling tests.

- project is Java project but Gatling is actually scala. So we need download and setup Scala SDK.


![Ivy and scala sdk](https://github.com/peterszatmary/just-like-that/blob/master/imgs/gatling-maven-demo/scala-setup.png)

![downloading scala sdk](https://github.com/peterszatmary/just-like-that/blob/master/imgs/gatling-maven-demo/scala-setup-2.png)


You can check if everything is ok with your Scala SDK setup  

![check if everything is ok with scala sdk](https://github.com/peterszatmary/just-like-that/blob/master/imgs/gatling-maven-demo/scala-sdk-is-ok.png)


- you need to create **scala** directory (on same hierarchy level like your java directory) and put here all Gatling tests.

![Structure of project](https://github.com/peterszatmary/just-like-that/blob/master/imgs/gatling-maven-demo/structure.png)


## First maven run 

Because of our bounding Gatling to execution phase (see **pom.xml**) you can run all test with just simple (at least) 

```shell
mvn verify
```

or

```shell
mvn install
```





