## Pipeline
|As a…|in order to…|I need …|
|---  |---         |---     |
|informatician|prepare data for submission|to transform BAML individuals to DCC donors in the expected file format (tsv)|
||prepare data for submission|to transform BAML samples to DCC samples/specimens in the expected file format (tsv)|
||prepare data for submission|to transform BAML VCF files to DCC SSM in the expected file format (SSM)|
||*create a release*|*a working instance of the dcc_release pipeline.*|
|*stakeholder*|*align architecture(s)*|*to evaluate the impact of the dcc_release pipeline.*|
|||*to evaluate the impact of the dcc_import portal*|
|devops engineer|automate deployments|*to evaluate the impact of the dcc_cm ansible tools*|
|*requirements engineer*|*support future projects*|*to evaluate the impact of the dcc_import portal.*|
||||

## Security
|As a…|in order to…|I need …|
|---  |---         |---     |
|*security developer*|*decide on design and implementation*|*a detailed specification of what API endpoints need authorization, filtering and redaction*|
||*start implementation*|*review and signoff from the intel AA team*|
||deploy my implementation,|to ensure that my solution can be deployed and configured with the dcc-portal|

## Federation
|As a…|in order to…|I need …|
|---  |---         |---     |
|*integration developer*|*decide on design and implementation*|*a detailed specification of what API endpoints need dispatching and aggregation and how sites will be discovered or registered.*|
|researcher|*achieve research goals*|see projects located in different sites|

## Workflows
|As a…|in order to…|I need …|
|---  |---         |---     |
|informatician|*start a workflow*|to be able to read donor,sample, specimen and resource(file) information.|
|| contribute new files created by a workflow|to be able to write resource meta information and associate it with donor/sample/specimen.|
