
## Problem
Getting started is a key driver in product adoption. Development and deployment of cloud-native applications rely on many cloud-based resources, to start a Spring project using Spring Cloud Azure libraries, developers need to first go to the Spring Initializr, after that developers also need to write their own code, create resources, configure parameters, debug and deploy applications.In addition, not all Spring Cloud Azure libraries are discoverable from the Spring Initializr .
So we decide to leverage the opensource projects to customize Spring Initializr for Azure.

## Goal

Provide an one-stop, feature-rich user experience spring initializr.
- Users can generate project with dependencies, sample codes, resources.
- Users can deploy the project on Azure with one click.
- Automatically generate development documentation for the selected dependencies and services.

### Target Users
We target two kinds of users:
- Users who use the online service just like https://start.spring.io/.
- Developers who use the libraries we provide to configure and deploy the service.

### MileStone-01: Spring initlizr dependencies

#### Goal
Provide an Azure specific initializr service for our spring customers with more features.All microsoft spring customers should target this initializr instead of spring initializr.

#### Features
- User shall able to visit the initializr by an URL.
- User shall able to generate, explorer, download and share Code.
- User shall able to add any library of Spring Cloud Azure as dependency.
- User shall able to add any library supported by https://start.spring.io/, by default user shall seee a list which Azure ones are on the top.
- User shall able to see a combination of Spring Boot and Java versions which are supported by Azure.
- User shall experience a consistent UI style with Azure Portal.
- Make all other docs link to this Azure initializr instead of Spring initializr.
- User shall able to use Azure Spring initializr within Visual Studio Code for Java. 





### MileStone-02: Configure Sample

#### Goal
Users shall able to generate code with pre-defined sample codes.

#### Features
- User shall able to select archetype of projects.
- User shall able to select samples with selected dependencies.
- User shall able to generate, explorer, download project with sample codes.
- The generated codes can be a single or multiple modules maven project.


### MileStone-03: Generate Resource

#### Goal
Users shall able to generate project with selected resource.

#### Features
- Users can select resources to run samples.
- Users can generate, explorer, download project contains terraform scripts.
- Provide readme with steps on running samples.


### MileStone-04: Deployment on Azure

#### Goal
Users shall able to generate project with selected configuration in github repository and run the project with Github Actions.

#### Features
- Users shall able to  can generate project to github repository.
- One key click to deploy samples on Azure/Github.

## Features for Developers
- The Azure Spring Initializr is configurable.
  - It can configure to add some default dependencies. 
  - It can add configurable profile or template.
  - The UI's theme, the logo's url, position, etc are configurable.

## Non-customer Facing Features
- Track the data usage: 
  - PV
  - UV
  - Selected options on page: dependencies, java versions, spring boot versions 
  - etc
- Show data on BI dashboard.

## Features Backlog
- The initializr can be integrated into ASC in Portal.



## Open Question
- Is resource options is related with Samples(Dependencies) or not?



