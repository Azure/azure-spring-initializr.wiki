
## Problem
Getting started is a key driver in product adoption. Development and deployment of cloud-native applications rely on many cloud-based resources, to start a Spring project using Spring Cloud Azure libraries, developers need to first go to the Spring Initializr, after that developers also need to write their own code, create resources, configure parameters, debug and deploy applications.In addition, not all Spring Cloud Azure libraries are discoverable from the Spring Initializr .
So we decide to leverage the opensource projects to customize Spring Initializr for Azure.

## Goal

Provide an one-stop, feature-rich Spring initializr.
- Users can generate project with dependencies, sample codes, Azure resources and documents.
- Users can deploy the project on Azure with one click.

## Target Users
We target two kinds of users:
- Users who use the online service just like https://start.spring.io/.
- Developers who use the libraries we provide to configure and deploy the service.

## Goals for Users

### MileStone-01: Spring initlizr dependencies

#### Goal
Provide an Azure specific initializr service for our spring customers with more features. All microsoft spring customers should target this initializr instead of spring initializr.

#### Features
- Users shall able to visit the initializr by an URL.
- Users shall able to generate, explore, download and share project.
- Users shall able to add any library of Spring Cloud Azure as dependency.
- Users shall able to add any library supported by https://start.spring.io/, by default user shall see a dependeny list which Azure ones are on the top.
- Users shall able to see a combination of Spring Boot and Java versions which are supported by Azure.
- Users shall experience a consistent UI style with Azure Portal.
- Users shall able to use Azure Spring initializr within Visual Studio Code for Java. 


### MileStone-02: Configure Sample

#### Goal
Users shall able to generate code with pre-defined sample codes.

#### Features
- Users shall able to select archetype of projects.
- Users shall able to select samples with selected dependencies.
- Users shall able to generate, explore, download project with sample codes.
- The generated codes can be a single or multiple modules maven project.


### MileStone-03: Generate Resource

#### Goal
Users shall able to generate project with selected resource.

#### Features
- Users shall able to select resources required to run samples.
- Users shall able togenerate, explore, download project contains terraform resource scripts.
- Users shall able to provision resources by following the document in the genereated project.


### MileStone-04: Deployment on Azure

#### Goal
Users shall able to generate project with selected configuration in github repository and deploy the project on Azure.

#### Features
- Users shall able to generate project to github repository.
- One key click to deploy samples on Azure/Github.

## Goals for Developers
- Developers can deploy and access service in their on-premise environment.
- Developers can customize the Azure Spring Initializr
  - Developers can configure to add more dependencies. 
  - Developers can add configurable template.
    - Users shall generate project base on default configured template.
  - Developers can configure the UI's theme, the logo's url, position.
  - Developers can configure their own sample codes.


## Non-customer Facing Goals
- Track the data usage: 
  - PV
  - UV
  - Selected options on page: dependencies, java versions, spring boot versions, samples, resources, etc.
- Show data on BI dashboard.
- Make all other docs link to this Azure Spring initializr instead of Spring initializr.


## Features Backlog
- The initializr can be integrated into ASC in Portal.



## Open Question
- Is resource options related with Samples(Dependencies) or not?



