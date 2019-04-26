### Installation

Running Concerto Platform through Docker container is the recommended way.

We don't endorse the method below for use in 'production' environment (i.e. testing real people) as it is. Hosting a web application on the public server in efficient and secure manner requires professional knowledge necessary to do so as there are many moving parts involved and considerations to make. Though it's an OK method to get it running locally relatively quickly.

Please follow steps below to install Concerto Platform:

1. Install **[docker](https://docs.docker.com/install/)** (v1.13 or newer)
1. Install **[docker-compose](https://docs.docker.com/compose/install/#install-compose)** (v1.21 or newer)
1. Install **[git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)**
1. Clone latest Concerto Platform source:

       git clone https://github.com/campsych/concerto-platform ~/concerto
   Replace `~/concerto` with path of your choice.
1. Change working directory to the path you've chosen:

        cd ~/concerto
1. **Replace default database password in:**
   * `./deploy/docker-compose/docker-compose.yml`

         MYSQL_ROOT_PASSWORD=root

   * and in the same file:

         DB_PASSWORD: root

1. Start up Concerto Platform docker-compose:

       cd ./deploy/docker-compose
       docker-compose up -d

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

#### Not working on Raspberry PI

ARM architecture is not supported. Mostly by MySQL database. Could work with a different database that works on ARM, i.e. Postgres. You'd need to rebuild the container yourself using our Dockerfile as a base.

#### Version in "./docker-compose.yml" is unsupported

You're not really using the recent version of Docker in your system. Please follow link above to Docker installation guide in order to get a recent one.

#### The paths X are not shared from OS X and are not known to Docker. You can configure shared paths from Docker -> Preferences... -> File Sharing

This is because on Mac OS by default Docker is not permitting mounts to root directory of the filesystem. Just do what it says or consider pulling Concerto files somewhere within your user's home directory (i.e. ~/concerto instead of /concerto).

