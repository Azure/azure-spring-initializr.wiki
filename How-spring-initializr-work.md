```mermaid
sequenceDiagram
    Client->>ProjectGenerationController: /starter.zip
    ProjectGenerationController->>ProjectGenerationInvoker: invokeProjectStructureGeneration

    ProjectGenerationInvoker-)ProjectGenerationController: ProjectGenerationResult
    ProjectGenerationController-)Client: starter.zip
```