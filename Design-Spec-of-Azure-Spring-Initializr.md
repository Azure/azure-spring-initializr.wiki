### Open Questions about Design Spec to discuss with PM

Open questions 
- What's the name of product.
- What's the domain.
- Where to host.
    - Host in Azue Service or others?
    - Which tenant to host.
    - Which subscription ot host.


### Other open questions
    
- If we use ASC to deploy the initializr, do we need to configure the yml to config server? because ASC use config server.

- The spring initializr by default use `ehcache` to cache data, do we need to change to redis?


- How to do collect and track data 
   > when the generate action is trigged, `eventPublisher` will publish an event.
- Option1: application listener, send message to eventhub, to kusto;
- Option2: application listener, log, to kusto;
- ...