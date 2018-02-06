## Risks
1) Not enough API's to hit to retrieve papers
2) grobid fails or we cannot handle load with single grobid instance
3) We cannot deploy to the web
4) D3 cannot fulfill our usability requirements i.e. we cannot have a good animated graph
5) Not enough interest in the project from prospective users
6) Neo4J cannot handle our data

## Risks by Quality Attributes
Risks By Quality Attributes:    
### Efficiency
* Neo4j cannot handle data load, Grobid cannot handle load
### Usability
* D3 cannot scale to have good animated graph
* Not enough API's to retrieve papers
* Not enough interest from users
### Reliability
* We cannot deploy our services to the web
* Grobid cannot handle load

## Contingencies, Mitigations and Risk Probabilities
### Not enough APIs to hit papers
#### Quality Attribute: Usability
#### Probability: Medium
#### Risk Exploration Analysis
* Dan and Mihai performed a spike and there are several api's available on Jan 15th. They found plenty of papers and libraries we could hit
#### Mitigation Actions
* We can:
    * We isolate this get-paper service to another component
    * we construct an asynchronous queue that we can load references onto to be processed
    * This means that we store references for each paper in a separate postgres table so that we can pull references at any time we want
    * this service will then hit the process-pdf-paper service that runs the parser and inserts into graphdb
#### Contingency Actions
* We use:
    * The clojure enlive web scraper tool
    * Bing search api: https://azure.microsoft.com/en-us/services/cognitive-services/bing-web-search-api/
    * google custom search api
    * web perform the search through a browser and parse the html. See here: https://groups.google.com/forum/#!topic/clojure/QwKmsLwLhjE this can be totally down in the BE

### Grobid fails or we cannot load a Grobid Instance
#### Quality Attribute: Efficiency, Reliability
#### Probability: low
#### Risk Exploration Analysis
* We know from last term that Grobid's performance on our local machines was too slow (Efficiency)
* But that was because we parsed entire papers, here we are only parsing title and references (at least a 10x improvement)
* Our local machines have ~2-4 cores each and < 4 Gb of memory and we know Grobid responds to more resources well (Test between my macbook air and my 8 core 16 Gb desktop)
* So it is likely we can just buy some more cloud resources to scale grobid (Efficiency)
* Furthermore we know Grobid is deployed via a docker container so we know we can deploy it to cloud services
#### Mitigation Actions
* We can:
    * Isolate Grobid to a microservice whose interface is RESTful
    * This ensures we can plug and play another product
#### Contingency Actions
* We use this clojure library: http://increasinglyfunctional.com/2013/12/05/parsing-pdfs-in-clojure/
* We use this java library and clojure java interop: https://itextpdf.com/
* We use Apache Tika directly

### We cannot deploy our stack to web
#### Quality Attribute: Usability
#### Probability: low
#### Risk Exploration Analysis
* Jeff performed a spike on this and wrote the "What cloud service should we deploy on?" document that lives on this wiki
* Results from that analysis were very positive, on both Microsoft Azure and Heroku we find good compatibility with our tech stack and within budget
* Mihai performed a spike to simulate pushing our tech stack to heroku. He ran into no problems for a simple hello world app on Feb 3.
#### Mitigation Actions
* We can:
    * We make sure that we have a Procfile, dockerfile, and leiningen (BE build tool) can build an uberjar at any point in development
#### Contingency Actions
* We do:
    * If for some reason we cannot deploy to heroku then we can deploy to azure via the uberjar or dockerfile
