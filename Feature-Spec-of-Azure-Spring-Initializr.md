## Problem
Getting started is a key driver in product adoption. Development and deployment of cloud-native applications rely on many cloud-based resources, to start a Spring project using Spring Cloud Azure libraries, developers need to first go to the Spring Initializr, after that developers also need to write their code, and create resources, configure parameters, debug and deploy applications. In addition, not all Spring Cloud Azure libraries are discoverable from the Spring Initializr.
So we decide to leverage the open source projects to customize Spring Initializr for Azure.

## Goal

Provide a one-stop, feature-rich Spring initializr for Azure Spring developers.
- Users can generate the project with dependencies, sample codes, Azure resources and documents.
- Users can deploy the project on Azure with one click.

## Target Users
We target two kinds of users:
- Users who use the online service just like https://start.spring.io/.
- Developers who use the libraries to configure and deploy the service.

## Goals for Users

### Milestone-01: Azure Spring Initlizr Dependencies

#### Goal
Provide an Azure specific initializr service for our Spring customers with more features. All Microsoft Spring customers should target this initializr instead of Spring initializr.

#### Features

- Users shall be able to visit the initializr by an URL.
- Users shall be able to generate, explore, download and share projects.
- Users shall be able to add Spring Cloud Azure libraries as dependencies based on scenarios.
- Users shall be able to add any library supported by https://start.spring.io/, by default users shall see a dependency list which Azure ones are on the top.
- Users shall be able to select up-to-date Spring Boot and Java versions that are supported by Azure.
- Users shall experience a consistent UI style with Azure Portal.
- Users shall be able to use Azure Spring initializr within Visual Studio Code for Java. 


### Milestone-02: Generate Samples

#### Goal
Users shall be able to generate code with pre-defined sample codes.

#### Features
- Users shall be able to select archetypes of projects. Possible archetypes show below:
  - MVC
  - Layered 
  - Serverless
  - Reactive 
  - Event-driven
- Users shall be able to select samples related to selected dependencies.
    - A sample to demonstrate basic usage of Azure Storage Blob.
    - A sample to demonstrate basic usage of Key Vaults.
- Users shall be able to generate, explore, and download project containing sample codes.
- The generated project can be a single or multiple modules project.
- Users shall be able to generate project to the Github repository. 
    - Users shall be able to push the generated project to a new Github repository. 
    - Users shall be able to push the generated project to an existing Github repository.


### Milestone-03: Generate Resources

#### Goal
Users shall be able to generate projects containing selected resources.

#### Features
- Users shall be able to select resources related to selected dependencies. Some resources are listed below:
  - Event Hubs
  - Service Bus
  - Key Vaults
  - Storage Blob
  - Cosmos DB
  - Azure Spring Cloud
- Users shall be able to generate, explore, and download the project containing terraform resource scripts.
- Users shall be able to provision resources by following the document in the generated project.


### Milestone-04: Deployment on Azure

#### Goal
Users shall be able to generate the project with selected configurations in Github repository and deploy the project on Azure.

#### Features
- Users shall be able to deploy the project on Azure.

## Goals for Developers
- Developers can deploy and access services in their on-premise environment.
- Developers can customize the Azure Spring Initializr
  - Developers can configure to add more dependencies. 
  - Developers can configure archetypes and samples.
  - Developers can configure repository to host generated project such as Github and Bitbucket. 
  - Developers can add configurable templates.
    - Users shall be able to generate project based on default configured template.
  - Developers can configure the UI's theme, the logo's url, and position.


## Non-customer Facing Goals
- Track the data usage: 
  - PV
  - UV
  - Selected options on the page: dependencies, java versions, spring boot versions, samples, resources, etc.
- Show data on BI dashboard.
- Make all other docs link to this Azure Spring initializr instead of Spring initializr.

