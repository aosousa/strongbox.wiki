# Strongbox

![](https://i.imgur.com/HZtPvIx.png)

Group C:
* André Sousa (201902618)
* Bruno Nascimento (201800049)
* Rafael Lima Joia (201902822)

[(Strongbox)](https://strongbox.github.io/) is an open source artifact repository manager to host and manage artifacts in various popular formats such as Maven and NPM, also providing additional features such as user and user role management in the platform for better control of who can do what. The project has been around since July 2013, and has seen a continuous increase in contributors since then, as seen in the image below:

![](https://i.imgur.com/UwwFHE6.png)

It remains a very active project, judging by the state of the repository as well as the moderation of issues, frequency of updates, and the active community in their chat. There are a lot of open issues (185 as of writing this), the majority of which with fantastic labeling regarding difficulty and appropriateness for first time contributors to open source projects, as well as over a thousand pull requests since the project was created. It is split into two main components:

 * Strongbox service (https://github.com/strongbox/strongbox) - the service that provides the REST API used by the web interface. This component is written in Java (Spring Boot), and is supported in Windows, Linux, and MacOS.
 
 * Strongbox web interface (https://github.com/strongbox/strongbox-web-ui) - web UI module for the artifact repository manager above. Issues for this component are also reported in the Strongbox service component. Written using the Angular framework (version 8) with 
TypeScript as the primary language.

The project is in a maintenance and primarily evolution phase with a good amount of issues to address, and the main goal of providing support to more and more layout providers such as PyPi, Composer, and Yum. With this in mind, we believe it is an important project as it provides a secure, browser and platform-independent system to manage different kinds of artifacts in different projects.