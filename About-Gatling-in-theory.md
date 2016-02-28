# About Gatling in theory

- As the core engine is actually protocol agnostic, it is perfectly possible to implement support for other protocols. 
- Supported protocol for now : HTTP, JMS.
- Having scenarios that are defined in code and are resource efficient are the two requirements that motivated to create Gatling.
- Gatling’s architecture is asynchronous as long as the underlying protocol.
- virtual users in test are messages instead of dedicated threads (you can therefore have huge amount of users in your test scenarios)
- with Gatling Recorder you can easily (after configuring your web browser with Gatling) generates tests just by browsing the web applications.
- For tests Gatling use DSL but you are also free to use pure Scala there if you would like.

