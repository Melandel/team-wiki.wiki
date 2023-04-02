We use 4 tools in order to monitor our apps on all 4 [deployment environments][envs]:
* [OpenSearch](https://opensearch.org/) (community-driven Elasticsearch+Kibana) for the indexation power and the instant log access (contrary to AppInsights' 5 minutes time buffer)
* [AppInsights](https://docs.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview) because it's integrated to our Azure deployments and can show the higher level sequence of API calls
* `FillMe`

## Resources
* You can find the links to both opensearch and appInsights in our Products' `Reference` wiki pages (cf [wiki structure][wiki_structure])

[envs]: https://www.google.com/search?q=foo
[wiki_structure]: https://www.google.com/search?q=foo