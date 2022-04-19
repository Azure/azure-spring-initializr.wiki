# How spring initializr generate a project

Spring Initializr has API to generate a project, like

```shell
curl -G https://start.spring.io/starter.zip -d dependencies=web -d javaVersion=11 -o demo.zip
```

But how this works internally?

## High level explanation 

When Spring Initializr receives such request, from server side perspective, it does the following things

[![](https://mermaid.ink/img/pako:eNo9jztuAzEMRK9CsNoA9gW2SOVcIEmphpBm1wr0i0Q5MAzfPXKya1Yz4ONgeGObHXjmJeQfe5aq9HkyicZI8dM7LPwFVPHd0fTlfxOh4kRlklLClRwW6UHpIqGD_ELRt-bTutErEqoopl1QqfkLdk-raCWnhqkhuSftaPEBjTSTDR5pp0crOh5fnx3-zDP5YfY8k_jAETWKd-PB2-PesJ4RYXgecutt2KT7QHsZeXhzXnPleZHQcGDpmj-uyfKstWOHTl7WKnGj7r_EcG-G)](https://mermaid-js.github.io/mermaid-live-editor/edit#pako:eNo9jztuAzEMRK9CsNoA9gW2SOVcIEmphpBm1wr0i0Q5MAzfPXKya1Yz4ONgeGObHXjmJeQfe5aq9HkyicZI8dM7LPwFVPHd0fTlfxOh4kRlklLClRwW6UHpIqGD_ELRt-bTutErEqoopl1QqfkLdk-raCWnhqkhuSftaPEBjTSTDR5pp0crOh5fnx3-zDP5YfY8k_jAETWKd-PB2-PesJ4RYXgecutt2KT7QHsZeXhzXnPleZHQcGDpmj-uyfKstWOHTl7WKnGj7r_EcG-G)

The second step (**apply default value if missing**) is required because of we only provide a few parameters, not all, for example, we don't tell the server which spring boot version should be used, so the server needs to figure it out based on the default value ( from server's configuration properties )

The most interesting part is the third step, basically in this step, it needs a function (in pseudo-code)something like this

```
rootProjectFilesPath = generate(projectGenerationRequest)
```

It is not very hard to implement such function, but if we want to do it in a flexible and extensible way, it is not quite easy.

Spring Initializr service itself is a spring boot application, but for every generation request, it builds a new `ApplicationContext` IoC container, and register all extension point into this newly created container, like this diagram shows

[![](https://mermaid.ink/img/pako:eNqdlMtOwzAQRX_F8gqkFtSiLvCiEmorxAYhus3GjSeJwbHNxKlIq_47zqNNgSQVZBGNNfcev2a8p6ERQBnN4CMHHcJS8hh5Gmjiv4WSoN14Pn9B8wahewQNyJ00emG0Q6MUICO3mePoAG920ta-AXkX7ElvzXtJklXQ5NcO89DlCK2wh974iWf_SBoPjesQusymy9SsFz4dIxbBcgTCrVUyrHIkrJP_4iFECFlSe5-NA4IyThwx0YCpCbyZi-LytA9ZBv0HgF5BMN5cTe4nIzKd3vnfbHZdJ8_Q3ylDfKmlk1zJHWCjWMpyFoNFS1XGWLLaAhZHTFUTcpN7XSvrXUBbN2c-Vt1FNYCWAVrUg1PQs6XhehH-8qscsdwlfcfeed2ngv6VeYUsV264jseXGu5v1LPe8-C6pRk561k6oilgyqXw78C-pATUJZBCQJkPBUS8pNNAH7w0t8IfzkpIv33KIq4yGFHub2Nd6JAy37RwFDVvSaM6fAGee5VG)](https://mermaid-js.github.io/mermaid-live-editor/edit#pako:eNqdlMtOwzAQRX_F8gqkFtSiLvCiEmorxAYhus3GjSeJwbHNxKlIq_47zqNNgSQVZBGNNfcev2a8p6ERQBnN4CMHHcJS8hh5Gmjiv4WSoN14Pn9B8wahewQNyJ00emG0Q6MUICO3mePoAG920ta-AXkX7ElvzXtJklXQ5NcO89DlCK2wh974iWf_SBoPjesQusymy9SsFz4dIxbBcgTCrVUyrHIkrJP_4iFECFlSe5-NA4IyThwx0YCpCbyZi-LytA9ZBv0HgF5BMN5cTe4nIzKd3vnfbHZdJ8_Q3ylDfKmlk1zJHWCjWMpyFoNFS1XGWLLaAhZHTFUTcpN7XSvrXUBbN2c-Vt1FNYCWAVrUg1PQs6XhehH-8qscsdwlfcfeed2ngv6VeYUsV264jseXGu5v1LPe8-C6pRk561k6oilgyqXw78C-pATUJZBCQJkPBUS8pNNAH7w0t8IfzkpIv33KIq4yGFHub2Nd6JAy37RwFDVvSaM6fAGee5VG)


```mermaid
sequenceDiagram
    Client->>ProjectGenerationController: /starter.zip
    ProjectGenerationController->>ProjectGenerationInvoker: invokeProjectStructureGeneration



    ProjectGenerationInvoker ->> ProjectGenerator: create new instance
    ProjectGenerationInvoker ->> ProjectGenerationInvoker: generateProject
    ProjectGenerationInvoker ->> ProjectGenerator: generate
    ProjectGenerator ->> ProjectGenerator: registerProjectDescription
    ProjectGenerator ->> ProjectGenerator: registerProjectContributors

    ProjectGenerator ->> ProjectGenerationInvoker:customizeProjectGenerationContext
    ProjectGenerationInvoker ->> ProjectGenerationContext: setParent
    ProjectGenerationInvoker ->> ProjectGenerationContext: registerBean - InitializrMetadata
    ProjectGenerationInvoker ->> ProjectGenerationContext: registerBean - BuildItemResolver
    ProjectGenerationInvoker ->> ProjectGenerationContext: registerBean - MetadataProjectDescriptionCustomizer

    ProjectGenerator ->> ProjectGenerationContext: refresh
    Note right of ProjectGenerationContext: Context ready
    ProjectGenerator ->> ProjectAssetGenerator: generate
rect rgb(191, 223, 255)
    ProjectAssetGenerator ->> ProjectAssetGenerator: initializerProjectDirectory
    loop Every ProjectContributor
        ProjectAssetGenerator->>ProjectContributor: contribute
    end
    end
    ProjectGenerator -->> ProjectGenerationInvoker: ProjectGenerationResult
    ProjectGenerationInvoker-->>ProjectGenerationController: ProjectGenerationResult
    ProjectGenerationController-->>Client: starter.zip
```


`io.spring.initializr.generator.project.DefaultProjectAssetGenerator#generate`