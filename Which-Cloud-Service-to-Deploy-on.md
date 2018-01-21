## The Contenders
- Heroku
- Amazon AWS
- Microsoft Azure

### Constraints
- Need to deploy easy with clojure and npm
- Need to deploy easy with both Postgres and Neo4j
- Neo4j has official support from: AmazonEC2, Heroku, Microsoft Azure

## Heroku
### Exec Summary: 
Great documentation for clojure, npm, postgres and neo4j. Supports every single one, is extensible and easily upgradable, good integration with git and several command line tools for handling data to and from local to remote. A compelling choice although we would probably want to buy the basic GrapheneDB tier. Heroku auto-detects the clojure `project.clj` file and works with it out of the box.
### References
See: 
- [Here](https://devcenter.heroku.com/articles/getting-started-with-clojure#introduction) for clojure deployment info
- [Here](https://elements.heroku.com/addons/graphenedb#standard-2) for neo4j deployment through GrapheneDB. The free plan gives us 1,000 nodes, 10,000 edges, Max query time 20s, SSL endpoints. The basic tier is $9/month and ups nodes and edges to 100k and 1 million respectively.
- [Here](https://devcenter.heroku.com/articles/getting-started-with-clojure#provision-a-database) for postgres integration. Free tier gives us 10k rows, no postgres logs a max of 20 connections and no in-memory cache which limits performance

## Amazon AWS
### Exec Summary
We cannot use S3 because that is for static web sites only. We can deploy the backend Elastic Beanstalk. The databases will cost money, easily over $200 for the rest of the semester. If we stick with postgres and neo4j it'll cost $468. Documentation isn't great and is mostly found in blogs.

### References
See:
- [Here](https://github.com/ktgit/lein-elastic-beanstalk) for leiningen deployment for Amazon Elastic Beanstalk. This looks like a custom plugin for leiningen and only has 8 stars.
- [Here](https://aws.amazon.com/rds/postgresql/) for info on getting postgres support via Amazon RDS. We do not get a free tier this is pay as you need. See [here](https://aws.amazon.com/rds/postgresql/details/) for storage and optimization information. And [here](https://aws.amazon.com/rds/postgresql/pricing/) for pricing. If grab 2 cpus, and 4 gigs of memory, with "moderate" network it'll cost $0.073/hour. If we grab 8 gigs of memory then that rises to $0.145/hour, which over a day is: ~$3.50/day, so if we run this from this day until the end of the semester then it is ~$200 (3.50 * (8 weeks * 7 days/week)) just for the postgres database. Neo4j integration, listed [here](https://aws.amazon.com/marketplace/pp/B071P26C9D) with RDS costs $0.200/hr which turns into ~$268 for the rest of the semester if we started it today. As far as storage limits I could not find any. If we switch postgres to dynamoDB then we get 25GB for free. 

## Microsoft Azure
### Exec Summary
Much cheaper that AWS, we can get 50 cpus, 50GB for free for basically $15/month. Good clojure integration, good documentation, good neo4j support but I could not find hard numbers on what we get.

### References
- [Here](https://coderead.wordpress.com/2014/04/16/running-clojure-on-azure-web-sites/) and [here](https://blog.jayway.com/2015/03/23/running-clojure-on-azure-websites/) for deployment via kudu and via uberjar. So good clojure integration.
- [here](https://azure.microsoft.com/en-us/pricing/details/postgresql/) for postgres details. This is **way** cheaper than aws, we can get 50 cpus for ~$15/month, 50GB for free then after that we get $0.072/GB/month after that. So we may not even hit these limits and only end up spending $30 for the next 2 months. For neo4j, it is officially supported on the platform, see [here](https://neo4j.com/blog/deploy-neo4j-microsoft-azure-part-2/) and [here](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/neo4j.neo4j-enterprise-edition?tab=PlansAndPrice). This is a bring your own license so I'm pretty sure we can use it for free.
- [here](https://medium.com/@to_pe/deploying-create-react-app-on-microsoft-azure-c0f6686a4321) for deploying a react-app via npm, there are actually a bunch of resources for this

## Conclusion
AWS is a non-starter, it is simply to expensive for what we need. We can't use S3 to deploy a static site because we do not have one. The only real decision is Heroku vs Azure. Both would work, Heroku has better integration with our web stack and more hard numbers on what we are getting. So I vote Heroku. Feel free to do your own research based on my references here.