# How To Run On Your Spigot Server

There are four things involved in getting the OW ecosystem running on your MC network.  
All can be found at the links in their appropriate sections below.

1. [Spigot plugin](#Spigot)
1. [Backend Server](#Backend)
1. Bungee Plugin
1. Front End

### Spigot
1. The plugin jar can be got from [the releases page](https://github.com/CSmither/opwatch/releases) in the zip file.  
Simply download and unzip and get the `opwatch-spigot` jar.

1. Place the jar inside your spigot plugins folder and restart server.

1. The config directory and file should be automatically created.

1. Shutdown the server and configure the plugin.

1. Restart spigot.

### Backend
1. The backend can either be got from [the releases page](https://github.com/CSmither/opwatch/releases) in the zip file as a jar, or from the [docker repo](https://hub.docker.com/r/smither/opwatch-server) as a container (Recommended method).

1. You **will** require a database for data to persist across backend server restarts though you can use the in memory database to testing/playing around.  
Once you have either of these sources continue to appropriate subheading.

#### As a Jar
3. Setup a config called `application.yaml`. Take a look at the `application.yaml` in the `resources/server` directory within the zip see the config options available

3. Start the server with`java -jar opwatch-server-*.yml`. Add any other command line args for memory etc as required.
#### As a Container (Recommended method)

3. Setup an environment variable file to configure the server. The following environment vars are available

| Variable | Meaning | Example |
|-|-|-|
| SPRING_DATASOURCE_URL | hostname of server | jdbc:mariadb://smither.org:3306/opwatch |
| SPRING_DATASOURCE_USERNAME | Username of database user | opwatch |
| SPRING_DATASOURCE_PASSWORD | Password for database user | pass.opwatch |
| SPRING_JPA_PROPERTIES_HIBERNATE_DIALECT | Spring dialect for database (probably want the following) | org.hibernate.dialect.MariaDBDialect |
| SPRING_DATASOURCE_DRIVERCLASSNAME | Driver for DB connection | org.mariadb.jdbc.Driver |
| SPRING_JPA_HIBERNATE_DDLAUTO | Database creation/update method | update |
| JWT_SECRET | Fixed String secret to use for JWT signing | RaNdOm_String_oDdwDdddddddf_chars_for_secret |

3. Setup an environment file for the database.

3. Examples of both environment files above can be found in the [repo](https://github.com/CSmither/opwatch/tree/develop/docker-compose/configs)

3. Create a docker-compose file such as the following
```yaml
version: "3"
services:
  server:
    image: smither/opwatch-server:testing
    ports:
      - "8888:8080"
    depends_on:
      - database
    env_file:
      - "server.env"
  database:
    image: mariadb:10.4.2-bionic
    env_file:
      - "db.env"
```

3. Start the database with compose  
`docker-compose start -d database`

3. Give the database about a minute to boot and stabalise

3. Start the backend with compose  
`docker-compose start -d server`