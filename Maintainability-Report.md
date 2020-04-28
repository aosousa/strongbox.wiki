# Maintainability Report

After our experience in contributing to the repository, we believe it is a very good choice for anyone looking to contribute to open source projects. The approval process, which requires a signed Individual Contributor License Agreement (ICLA), can be a bit intimidating for beginners in this field, but in the end it is still a simple process to go through. There is a wide variety of issues to address either in the Strongbox service component or the web UI component, making it so developers with different experiences in the programming languages used for these components can contribute to the project in various ways.

Regarding the maintainability of this project, it depends on what kind of issues are being tackled. There are more complex ones for the Strongbox service component itself, which depend on other issues (and some of these depend on fixes from other open source projects), which can scare off some contributors, but there are also a lot of other, smaller issues that do not require a large amount of effort to fix/implement, and they are easy to filter out through the repository’s great issue management. 

Here are some pros and cons we identified regarding the maintainability of this project, as well as how contributions are made to it:

**Pros:**

* The repository’s issue list is extremely well organized, providing filters for issues that were better suited towards first time contributors (as was our case);
* The issues themselves are described in a lot of detail, making it easier for the contributors to know exactly what parts of the code need to be changed or added;
* Very helpful and active community in the chat mentioned in the issue descriptions, especially the repository owners themselves;
* Detailed guides for both regular users and developers;
* Detailed code standards make contributors come into contact with what is expected in (most) company environments as well.

**Cons:**

* Compatibility issues and less testing done on Windows should be mentioned somewhere (either on the repository or the documentation website) so users developing on Windows know what to expect at first;
* While the repository’s documentation was great and contained very detailed guides, the source code itself could have more (or just more informative) comments;

Lastly, transitioning all this information into an evaluation of the repository’s individual artifacts using a Likert scale from 1 (terrible) to 5 (excellent), we agreed on the following: 

* **Documentation:** (5/5). The repository’s documentation website contains great guides for both regular users and developers, a detailed coding standard guide for contributors to follow, and various examples for the different tools that are supported by Strongbox.
* **Source Code:** (4/5). High quality source code with enforced standards before pull requests can even be accepted, which makes it so contributors know what to expect when opening new files and also know what to do (and not do) when contributing themselves. Could use more (or just more informative) comments in some files.
* **Community Support:** (5/5). Very active community in the chat, where the repository owners can be found at what feels like 24/7. Even if they are not around, there are other members that can assist when required.
* **Approval Process:** (2/5). Despite the fact that the leaders are very communicative and proactive, the approval process, which requires a signed Individual Contributor License Agreement (ICLA), is obscured and not intuitive. In theory, all open source projects must preach freedom of sharing and collaboration, but, in order to collaborate in this project, we must sign a document first.