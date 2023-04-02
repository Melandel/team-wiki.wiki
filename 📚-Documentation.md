`FillMe` uses one single transversal wiki for all teams, which this page is part of.

You can find any team's section of the wiki under the root child page [Domains][domains].

## Documentation Sources
* This wiki
* `FillMe`
* `FillMe`

## Our team's subwiki structure (IMPORTANT)
Our `FillMe` Unit Team's wiki is structured as follow:

```
Evaluation
    |-- Onboarding                            // Everything a newcomer needs to know in order to work within our younit
    |-- Organization                          // Vision about team work, team spirit, expectations from each other, etc
    |-- Retrospectives                          // Minutes of our retrospective meetings
    |-- Technical debt & Technical excellency   // Minutes of our technical meetings
    |-- Team objectives                         // Minutes of our team objectives meetings
    |-- Products                                  // Technical and functional documentation about the Products managed by the team
    |-- Projects                                  // Technical and functional documentation about ongoing/potential projects
    |-- Archive                               // Storage for elements that exist only to be referenced elsewhere
```

## 🚩 Products pages
Each Product wiki page is parent to the pages of the related git repositories, under which the [divio documentation system structure][divio_doc_structure] is implemented:
| Document type | Use Case |
| ------------- | -------- |
| **🚀 Tutorials** | Introduce the application to developers |
| **📕 How-to guides** | Cover key tasks and operations and common problems |
| **📖 Topics** | Clarify and discuss of key topics |
| **🔍 Reference** | Cover tools, components, commands and resources |

```
Template:                                        In practice:

<Team Name>                                      FillMe
    |-- Products                                     |-- Products
        |-- <ProductName>                                |-- FillMe
            |-- <listing of tutorials>                       |-- 🚀 Get Started
            |-- <listing of how-to guides>                   |-- 📕 How-to
            |-- <listing of topics>                          |-- 📖 Background
            `-- <listing of reference items>                 `-- 🔍 Reference
                                                         |-- FillMe
                                                             |-- 🚀 Get Started
                                                             |-- 📕 How-to
                                                             |-- 📖 Background
                                                             `-- 🔍 Reference
                                                         |-- FillMe
                                                             |-- 🚀 Get Started
                                                             |-- 📕 How-to
                                                             |-- 📖 Background
                                                             `-- 🔍 Reference
                                                         |-- etc.


```

[domains]: https://www.google.com/search?q=foo
[divio_doc_structure]: https://documentation.divio.com/introduction