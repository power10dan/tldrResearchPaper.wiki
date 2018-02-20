## Installation
First thing you want to do is go to the neo4j [operations manual](https://neo4j.com/docs/operations-manual/current/installation/) and download it for your platform. Because I am on arch linux mine simple looked like this:
```
sudo pacman -S neo4j-community
```

make sure you grab the community version. Neo4j community version is GPL 3 so we can use it in our project even if our project isn't open source. Their enterprise edition is under a separate licenses. 

Once you have it installed you can start it by running
```
neo4j start
```
or the preferred method using systemd:
```
sudo systemctl start neo4j
```

of if you are running from an executable directly:

```
./neo4j start
```
any other issues starting? See [here](https://github.com/neo4j/neo4j/issues/9349)

then you can verify that the server started by driving to `http://localhost:7474/`. You should then be able to log in to the dashboard with user `neo4j` and password `neo4j`, and be greeted with a dashboard.


### Mandatory Post Installation
After installation you need to do the following in order to have the app function properly:
1. Upload some file, it doesn't matter what it is, after that open the neo4j dashboard and run the following:
```cypher
CREATE CONSTRAINT ON (p:Uploaded) ASSERT p.title IS UNIQUE
CREATE CONSTRAINT ON (c:Cited) ASSERT c.title IS UNIQUE
CREATE INDEX ON :Uploaded(pgid)
```
After creating those constraints you need to add the `apoc` plugin in order for the performant versions of `get-all-shared-children` or `getChildrenInter` api. To do this follow the instructions listed [here](https://github.com/neo4j-contrib/neo4j-apoc-procedures). Basically just download the latest jar file and put it in your neo4j plugin directory. For me this was: `apoc-3.2.3.5-all.jar` and the plugin location was: `/usr/share/java/neo4j/plugins` yours may be different this was on Arch Linux. After that you can open the neo4j dashboard and run the following to check it is installed:
```cypher
RETURN apoc.version()
```

Now you need to whitelist apoc to allow it to reach all the sensitive node porperty data by adding this to the config file:
```
dbms.security.procedures.unrestricted=apoc.*
```
You can check the location of the config file [here](https://neo4j.com/docs/operations-manual/current/configuration/file-locations/). If you're on linux chances are that it is in `/etc/neo4j/neo4j.conf`

And you should get a response that looks like:
```cypher
apoc.version()
"3.2.3.5"
```
