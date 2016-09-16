# DMS ICGC/DCC

`Intent: discussion document - get this into Jira`

## EPICS


### Demo

* As a CCC/OHSU stakeholder, in order to get buyin from external stakeholders and level of effort to implement and support, I need to demo the portal, with OHSU data to OHSU and Intel stakeholders.


### Pipeline

* As a CCC informatician, in order to integrate my project's data, I need to be able to run the DCC ETL pipeline.

* As an OHSU stakeholder, in order to see the utility of CCC, I need to be able to interact (query, view and submit workflows) with the BAML data

* As an OHSU stakeholder, in order to see the utility of CCC, I need to be able to interact (query, view and submit workflows) with the Pancreatic study (Boutrous) all the cancer types in CGD.



### Security

* As a CCC security administrator, in order to protect my project's data, I need to be specify what users have access to the data.  This shall be administered and enforced by the existing and planned Access Control components.


### Workflows

* As a CCC informatician, in order to start a workflow, I need to be able to read donor,sample, specimen and resource(file) information.  This shall be accessible in a programmatic way.
* As a CCC informatician, in order to contribute new files created by a workflow, I need to be able to write resource meta information and associate it with donor/sample/specimen.  This shall be accessible in a programmatic way.


### Federation

* As a CCC researcher, in order to achieve research goals, I need to see projects located in different sites.


## STORIES

### Branding

* As a CCC informatician, in order to support my internal customers, I need to be able to change logos, text and links from my instance.

### Pipeline

* As a OHSU informatician, in order to prepare data for submission, I need to transform BAML individuals to DCC donors in the expected file format (tsv)

* As a OHSU informatician, in order to prepare data for submission, I need to transform BAML samples to DCC samples/specimens in the expected file format (tsv)

* As a OHSU informatician, in order to prepare data for submission, I need to transform BAML VCF files to DCC SSM in the expected file format (SSM)

* As a OHSU informatician, in order to create a release, I need a working instance of the dcc_release pipeline.

* As a CCC technical stakeholder, in order align architecture(s), I need to evaluate the impact of the dcc_release pipeline.

* As a CCC devops engineer, in order automate deployments, I need to evaluate the impact of the dcc_cm ansible tools.

* As a CCC requirements engineer, in order to support future projects, I need to evaluate the impact of the dcc_import portal.

* As a CCC technical stakeholder, in order align architecture(s), I need to evaluate the impact of the dcc_import portal.

```
Initial source data transform (BAML tsv)
Deploy, configure, and setup dcc-import
Run minimal spark pipeline
Integrate with CCC rack infratstructure
Share pipeline infrastructure?
Required resources?
Reconcile and update dcc-cm for deployments
How to combine “release” with new data?
How to add new studies without starting over?
```


### Security

* _Context: As discussed in Toronto, assumption is that we will proxy the [portal's API endpoints](http://docs.icgc.org/portal/api-endpoints/) as opposed to the as-is solution which proxies Elasticsearch_

* As a CCC security developer, in order to decide on design and implementation, I need a detailed specification of what API endpoints need authorization, filtering and redaction.

* As a CCC security developer, in order to start implementation, I need review and signoff from the intel AA team.

* As a CCC security developer, in order deploy my implementation, I need to ensure that my solution can be deployed and configured with the dcc-portal.

```
Resolve any UX issues with filter injection (Project Codes)
Integrate existing DMA Auth code from DMS PR
Verify portal API works with Intel AC system
```



### Federation

* _Context: assumptions inherit from Security_

* As a CCC integration developer, in order to decide on design and implementation, I need a detailed specification of what API endpoints need dispatching and aggregation and how sites will be discovered or registered.


```

Update CF’s GA4GH based proxy / relay
Update CF’s GA4GH response re-construction
Data combination / Append
Aggregated data types (still open)

```
 

### Workflows

* As a CCC informatician, in order to start a workflow, I need to be able to read donor,sample, specimen and resource(file) information.

* As a CCC informatician, in order to contribute new files created by a workflow, I need to be able to write resource meta information and associate it with donor/sample/specimen.



# Notes

## Whiteboard
![image](https://cloud.githubusercontent.com/assets/47808/18569076/4d6c47a0-7b55-11e6-9392-d56540ff8480.png)

![image](https://cloud.githubusercontent.com/assets/47808/18569125/95214d2a-7b55-11e6-95b9-95d1ed94844e.png)

![image](https://cloud.githubusercontent.com/assets/47808/18569174/e38bf9ec-7b55-11e6-818c-215e16be27b0.png)

 
## Site Level Flow
![image](https://cloud.githubusercontent.com/assets/47808/18569640/bcddf874-7b58-11e6-871c-eba07327231e.png)

## Federated Flow
![image](https://cloud.githubusercontent.com/assets/47808/18569645/c4e9e7da-7b58-11e6-87b4-6a8de25c8529.png)