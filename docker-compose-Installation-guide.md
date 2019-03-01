### Installation

Installing Concerto Platform through docker-compose is currently a recommended way. We're retiring any past installation methods and they will no longer be supported.

Please follow steps below to install Concerto Platform:

1. Install **[docker](https://docs.docker.com/install/)** (v1.13 or newer)
1. Install **[docker-compose](https://docs.docker.com/compose/install/#install-compose)** (v1.21 or newer)
1. Install **[git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)**
1. Clone latest Concerto Platform source:

       git clone https://github.com/campsych/concerto-platform /concerto
   Replace `/concerto` with path of your choice.
1. **Replace default database password in:**
   * `/concerto/docker-compose/docker-compose.yml`, line 10

         MYSQL_ROOT_PASSWORD=root

   * `/concerto/docker-compose/config/parameters.yml`, line 7

         database_password: root

1. Start up Concerto Platform docker-compose:

       cd /concerto/docker-compose
       docker-compose up --build -d
   Replace `/concerto` with path you selected in previous step.

### Running Administration Panel

When installation is successfully finished. You should now be able to access Concerto Platform administration panel by going to:
`http://localhost/admin`
(assuming you installed it on localhost).

Default login and password is:

Login: **admin**

Password: **admin**

**You should immediately change your login and password when logging in for the first time!**

### Troubleshooting

#### 0.0.0.0:80: bind: address already in use or 0.0.0.0:3306: bind: address already in use

Ports needed for concerto's web server (80) or database (3306) are already taken by other things running on your system. You could change ports concerto is using in `docker-compose.yml` file. Or stop services using these ports.

Example mapping - concerto web server listening on port 8080 on the host machine:

    ports:
      - 8080:80


#### Service 'concerto' failed to build: unauthorized: authentication required

You need a Docker account to download images from Docker Hub and be logged in.

#### Not working on Raspberry PI

ARM architecture is not supported. Mostly by MySQL database. Could work with a different database that works on ARM, i.e. Postgres.

#### Version in "./docker-compose.yml" is unsupported

You're not really using the recent version of Docker in your system. Please follow link above to Docker installation guide in order to get a recent one.

#### The paths X are not shared from OS X and are not known to Docker. You can configure shared paths from Docker -> Preferences... -> File Sharing

This is because on Mac OS by default Docker is not permitting mounts to root directory of the filesystem. Just do what it says or consider pulling Concerto files somewhere within your user's home directory (~/concerto instead of /concerto).

