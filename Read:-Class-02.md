# Readings: Cloud Security Principles and Frameworks


## Explain the levels of abstraction in AWS to someone without a technical background.
Levels of Abstraction in AWS:

    Instances (Virtual Machines): Like virtual computers where you control everything.

    Containers: Lightweight packages for your apps. You control the resources they use (Data Plane).

    Functions (AWS Lambda): Just upload your code; AWS runs it when needed. No server worries.

    Bare Metal: Direct access to real hardware. Useful for special features.

    Full Container Abstraction (AWS Fargate): AWS manages everything, and you deal only with your apps.
 
## What are the control plane and data plane responsible for in container abstraction?
Control Plane and Data Plane in Containers:

    Control Plane: Manages containers, like a supervisor.

    Data Plane: Provides resources for containers (CPU, Memory), usually managed by users. Fargate makes AWS 
                handle this part.
## Where does AWS Lambda fall in the layers of abstraction and what makes it so special?
AWS Lambda in Abstraction Layers:

    Layer: No Servers to Manage (Serverless)

    Special: Reacts to events, no infrastructure hassles, cost-efficient.

    Where It Is: Highest level. Just write your code; AWS takes care of the rest. Great for short tasks 
                 triggered by events.
