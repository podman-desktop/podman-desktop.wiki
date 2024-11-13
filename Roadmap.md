# Podman Desktop Roadmap
This roadmap is a 6-9 month forward-looking expectation of what we plan to focus on.

## Mission Statement
Podman Desktop, provides to applications developers an intuitive and user-friendly interface to work with containers and Kubernetes with ease from a single tool. 

## Roadmap Intro
This roadmap is thematically tied to different areas:
1. Initial Installation & Setup
2. Tooling Foundations
3. Container Management
4. Kubernetes Support
5. Ecosystem and Extensibility

Releases occur every 6 weeks. While working on a current release, we plan the following release. We thematically break the major functionality into epics that have sub-issues that can span many sprints, and sometimes across multiple releases.

The epics and features that roll into a milestone are determined by pull request readiness of the feature at the time a milestone begins. In other words, we only place into milestone features that are code complete and waiting for master-integration and testing.

## 1 - Initial Installation & Setup
Podman Desktop should provide an installation & setup flow that enables a developer to work with containers and Kubernetes from their local workstation. Podman Desktop should install everywhere and allow the installation and setup of the required dependencies. Developers should just be "all set" to work with containers and/or Kubernetes by downloading Podman Desktop. To empower new users transitioning to Podman, we'll prioritize features that ensure familiarity and minimize disruption during the changeover.

On the other hand, a lot of new users are coming to Podman Desktop with already installed configuration
- Hardened update mechanism for extensions and their dependencies
- Improved support of users installing via Brew
- Creation of Podman context at setup
- Docker Compatibility Screens
- Enriched Onboarding and setup flows

## 2 - Tooling Foundations
Podman Desktop has established foundations for its UI and the layout. Now, we're focusing on enhancing its user experience and solidifying its unique identity as well as improving based on user feedback. The number of features has been growing and the UI, the UX and the aesthetics have to continuously evolve to ensure efficient workflows and experiences. 
Furthermore, we're committed to gathering user feedback and understanding how Podman Desktop is being used in real-world scenarios. This will be crucial for identifying areas for improvement, prioritizing future development, and ultimately ensuring that Podman Desktop continues to meet the evolving needs of our users.

- Task Manager for ongoing activities and history of past actions (build image, deploy to registry)
- Revamped status bar
- New workflows to gather community feedback and bring awareness on experimental features
- Dashboard cleanup
- Embedded Terminal


## 3 - Container Management
When developers are building containers, they need the ability to quickly get information about the containers, being able to inspect them, understand how they've been built, their different layers, all the ports and environment variables that are getting configured. When developers are working with the containers, they want easy access to the logs, to be able to jump into a fully functional terminal so they can execute commands in the container and more easily debug the processes/applications running in the container. 

- Improved Logs view
- Click to start container
- Container security helper
    - Keeping image up-to-date, free from CVEs
    - Hints and recommendations
- Support for Podman Quadlets
- SBOM Generation


## 4 - Kubernetes Support
Podman provides a large set of capabilities related to Kubernetes. Podman can run Kubernetes objects locally, can generate Kubernetes manifests and more. Podman Desktop integrates those features to simplify the transition from containers up to Kubernetes. 
On the other hand, running and configuring Kubernetes locally is hard and requires developers to deal with an increased level of complexity. Podman Desktop should enable the developer to easily get local Kubernetes running with the minimum tools needed for them. 
As the goal of Podman Desktop is to help developers with both containers and Kubernetes, the capabilities for managing Kubernetes resources on a cluster are getting enriched release after release. 

- Port Forwarding for deployment, services
- Image sharing with local K8s providers
- Better events view for kubernetes resources
- Move 2 Kube
- Logging and Tracing 
- Network Analysis 



## 5 - Ecosystem and Extensibility
Podman Desktop should be a platform that evolves with the needs of its users and the container ecosystem. To achieve this, we're prioritizing extensibility of the tool. This means not only supporting additional providers and registries but also providing robust extension points throughout Podman Desktop's UI.  Developers can leverage these points to seamlessly integrate their own tools and workflows, customizing the desktop experience to perfectly match their unique requirements. Whether it's adding specialized debugging tools, integrating with CI/CD pipelines, or creating custom visualizations of container data, the possibilities should remain open.

- Recommendation API
- Online Catalog of extensions
- IDE plugins-compatibility
- Refined Documentation / Blog post and materials
 
