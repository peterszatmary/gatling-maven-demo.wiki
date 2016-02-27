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