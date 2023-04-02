We deploy most of our apps as `AppType` on all 4 [deployment environments][envs].

## Live configuration modifications
Azure has a feature for modify the configuration of a running Azure App Service and have the modifications taken in account instantly called [App Service Editor][app_service_editor].

This is handy when you want to quickly change the configuration on a running application, for example if you want to activate fakes on your application for testing purposes.

## Deployment-time configuration modifications
Giving the possibility to all developers to change the configuration files inadvertently feels risky.

For this reason, we apply a practice called [config as code][configAsCode] where all deployment-time configurations are stored in a dedicated git repository.

## Locally-run application configuration
Because of this principle of `config as code`, when you run a solution locally, make sure you check how the configuration items are loaded.

It is likely that the local configuration files are _ignored or overwritten_!

Also, because the settings are fetched on Azure Ressources, your application/requests must be linked to your Azure Account.

## Resources
* You can find the links to both live modifications and deployment-time modifications in our Products' `Reference` wiki pages (cf [wiki structure][wiki_structure])

[envs]: https://www.google.com/search?q=foo
[app_service_editor]: https://github.com/projectkudu/kudu/wiki/App-Service-Editor
[configAsCode]: https://www.perforce.com/blog/vcs/configuration-as-code
[wiki_structure]: https://www.google.com/search?q=foo