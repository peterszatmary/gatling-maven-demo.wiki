# How to run  Gatling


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


## Reports after run

after run Gatling creates for us really great and useful HTML reports. You can find them in **target/gatling/results/...../**

You have also history of Maven Gatling runs in target directory

![Reports with Gatling](https://github.com/peterszatmary/just-like-that/blob/master/imgs/gatling-maven-demo/target-gatling.png)


If you wish you can find more about [reports on Gatling site](http://gatling.io/docs/2.1.7/general/reports.html#reports).
