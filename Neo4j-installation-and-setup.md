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
any other issues starting? See [here](https://github.com/neo4j/neo4j/issues/9349)

of if you are running from an executable directly:

```
./neo4j start
```

then you can verify that the server started by driving to `http://localhost:7474/`. You should then be able to log in to the dashboard with user `neo4j` and password `neo4j`, and be greeted with a dashboard.

