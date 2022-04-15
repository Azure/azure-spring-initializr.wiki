## Problem
Getting started is a key driver in product adoption. Development and deployment of cloud-native applications rely on many cloud-based resources, to start a Spring project using Spring Cloud Azure libraries, developers need to first go to the Spring Initializr, after that developers also need to write their own code, create resources, configure parameters, debug and deploy applications.In addition, not all Spring Cloud Azure libraries are discoverable from the Spring Initializr .
So we decide to leverage the opensource projects to customize Spring Initializr for Azure.

## Goal

Provide an one-stop, feature-rich Spring initializr for Azure Spring developers.
- Users can generate project with dependencies, sample codes, Azure resources and documents.
- Users can deploy the project on Azure with one click.

## Target Users
We target two kinds of users:
- Users who use the online service just like https://start.spring.io/.
- Developers who use the libraries to configure and deploy the service.

## Goals for Users

### Milestone-01: Azure Spring Initlizr Dependencies

#### Goal
Provide an Azure specific initializr service for our Spring customers with more features. All microsoft Spring customers should target this initializr instead of Spring initializr.

#### Features

- Users shall be able to visit the initializr by an URL.
- Users shall be able to generate, explore, download and share project.
- Users shall be able to add Spring Cloud Azure libraries as dependencies base on scenarios.
- Users shall be able to add any library supported by https://start.spring.io/, by default user shall see a dependeny list which Azure ones are on the top.
- Users shall be able to select up-to-date Spring Boot and Java versions which are supported by Azure.
- Users shall experience a consistent UI style with Azure Portal.
- Users shall be able to use Azure Spring initializr within Visual Studio Code for Java. 


### Milestone-02: Generate Samples

#### Goal
Users shall be able to generate code with pre-defined sample codes.

#### Features
- Users shall be able to select archetype of projects. Possible archetypes shows below:
  - MVC
  - Layered 
  - Serverless
  - Reactive 
  - Event-driven
- Users shall be able to select samples related with selected dependencies.
    - A sample to demonstrate basic usage of Azure Storage Blob.
    - A sample to demonstrate basic usage of Key Vaults.
- Users shall be able to generate, explore, download project contains sample codes.
- The generated project can be a single or multiple modules project.
- Users shall be able to generate project to github repository. 
    - Users shall be able to the generate project to a new github repository. 
    - Users shall be able to the generate project to an existing github repository.


### Milestone-03: Generate Resources

#### Goal
Users shall be able to generate project contains selected resources.

#### Features
- Users shall be able to select resources related with selected dependencies. Some resources are listed below:
  - Event Hubs
  - Service Bus
  - Key Vaults
  - Storage Blob
  - Cosmos DB
  - Azure Spring Cloud
- Users shall be able to generate, explore, download project contains terraform resource scripts.
- Users shall be able to provision resources by following the document in the genereated project.


### Milestone-04: Deployment on Azure

#### Goal
Users shall be able to generate project with selected configuration in github repository and deploy the project on Azure.

#### Features
- Users shall be able to deploy project on Azure.

## Goals for Developers
- Developers can deploy and access service in their on-premise environment.
- Developers can customize the Azure Spring Initializr
  - Developers can configure to add more dependencies. 
  - Developers can configure archetypes and samples.
  - Developers can configure repository to host generated project such as Github and Bitbucket. 
  - Developers can add configurable template.
    - Users shall be able to generate project base on default configured template.
  - Developers can configure the UI's theme, the logo's url, position.


## Non-customer Facing Goals
- Track the data usage: 
  - PV
  - UV
  - Selected options on page: dependencies, java versions, spring boot versions, samples, resources, etc.
- Show data on BI dashboard.
- Make all other docs link to this Azure Spring initializr instead of Spring initializr.

