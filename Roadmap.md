# Podman Desktop Roadmap
This roadmap is a 6-9 month forward-looking expectation of what we plan to include in Podman Desktop.

## Mission Statement
Podman Desktop (upstream), provides to applications developers capabilities to build, run and manage containers, in the context of targeting Kubernetes as deployment environment.

## Roadmap Intro
This roadmap is thematically tied to different areas:
1. Provider Installation & Setup
2. Container Management
3. Enterprise Capabilities
4. Kubernetes Support
5. Ecosystem and Extensibility

Releases occur every three weeks. While working on a current release, we plan the following release. We thematically break the major functionality into epics that have sub-issues that can span many sprints, and sometimes across multiple releases.

The epics and features that roll into a milestone are determined by pull request readiness of the feature at the time a milestone begins. In other words, we only place into a milestone features that are code complete and waiting for master-integration and testing.

# May 2022 (Covering May - December)

## Provider Installation & Setup: Smooth installation of container engines and local kubernetes
Podman Desktop should provide an installation & setup flow that enables a developer to work with containers. Podman Desktop should install everywhere and allow the installation and setup of a desired Provider's dependencies and dedicated tooling. Developers should just be "all set" to work with containers by downloading Podman Desktop. Initially, we'll target Podman and OpenShift Local as providers - but eventually in the future, other providers would be able to plug a different engine into the tool (see Ecosystem and Extensibility).

- [ ] Cross-platform installation and configuration flow for Podman provider
- [ ] Cross-platform installation and configuration flow for OpenShift Local provider
- [ ] System Tray Helper to start/stop providers and get statuses
- [ ] Update Mechanism for Providers dependencies
- [ ] Auto-update for Podman Desktop

## Tooling Foundations: Layout, tray and aesthetics 
As we are only getting started on this new tool, there are some basic foundations that we need to get in place so the tool provides its own feeling and experience to application developers who are working with containers. We'll be focusing and iterating on the general layout of the tool along with all its different components. Similarly, the UI and aesthetics of the tool will shape together during the following months.
In the same vein, we'll setup the basic foundations for the tool so we can better understand how the tool is used and allow users to easily provide feedbacks. This is going help determine users' needs and future requirements.

- [ ] Define navigation patterns: left sidebar, list/details layout, expand/focus mode
- [ ] Ability split the window
- [ ] Task Manager for ongoing activities and history of past actions (build image, deploy to registry)
- [ ] Telemetry 


## Container Management: The basics to easily work with containers
When developers are building containers, they need the ability to quickly get information about the containers, being able to inspect them, understand how they've been built, their different layers, all the ports and environment variables that are getting configured. When the developers are working with the containers, getting an easy access to the logs, jumping into a fully functionnal terminal so they can execute commands in the container and more easily debug the processes/applications running in the container. 

- [ ] List all user's local images
- [ ] Build an image from local dockerfile/containerfile
- [ ] Start container
- [ ] List Containers
- [ ] Containers' details: Access logs, image details, terminal, stats and resource usage
- [ ] Summary of running containers used ports and volumes
- [ ] Search for image 
- [ ] Push image to registry
- [ ] Compose support

## Configuration Capabilities: Basics and enabling enterprise developers
Dealing with the configuration aspects of the container engine directly from the CLI could be painful. Also there are settings and configurations that are absolutely required for developers who are working in their corporate environment. Podman Desktop should provide a way to enable the enterprise developers to setup their environment properly: setting up registries, proxies and networks. 
Podman Desktop should also enable a developer to configure their Podman's machines. 

- [ ] Podman Machine Management
- [ ] Registries Configuration
- [ ] Proxy Configuration
- [ ] Network Settings
- [ ] Volume Configuration

## Kubernetes Support: Basics
Running and configuring Kubernetes locally is hard and requires developers to deal with a an increased level of complexity. Podman Desktop should enable the developer to easily get a local kubernetes running with the minimum toolset needed for them. For that, we'll look at bringing in OpenShift Local, for providing an initial Kubernetes provider. 
Podman Desktop should also enable to the developers to more easily deploy their application on Kubernetes. In a first time, we'll enable capabilities allowing deployment of local images and basic features allowing to interact with pods. 

- [ ] OpenShift Local 
- [ ] Listing Pods
- [ ] Pods details, agregated view of logs, terminal in container
- [ ] Deploy local image
- [ ] Deploy manifests

## Ecosystem and Extensibility: Enabling other Providers
Podman Desktop should be easy to extend, in particular to add support of other Providers which will be the primary focus right now. We'll get started started on the extensibility model, by defining the extension points. We expect to provide the ability to other container engine or kubernetes flavor, to plug into Podman Desktop. 

- [ ] Define Provider API
- [ ] Extension points definition
- [ ] Documentation about extensibility
 


# Parked ideas for later

- DevSandbox as a Provider
- Container pre-requisites checks for OpenShift
- Container security helper
    - Keeping image up-to-date, free from CVEs
    - Hints and recommendations
- Kubernetes (upstream) Provider
- Microshift Provider
- CLI with auto-complete and command helper
- Embeded tutorials and guides
- Network visualization graph: 
  - What's running on my daemon?
  - What does my network path look like?
  - How is everything tied together?
