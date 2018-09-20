### Installation

Installing Concerto Platform through docker-compose is currently a recommended way. We're retiring any past installation methods and they will no longer be supported.

Please follow steps below to install Concerto Platform:

1. Install **[docker](https://docs.docker.com/install/)** (v1.13 or newer)
1. Install **[docker-compose](https://docs.docker.com/compose/install/#install-compose)** (v1.21 or newer)
1. Install **[git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)**
1. Clone latest Concerto Platform source:

       git clone https://github.com/campsych/concerto-platform /concerto
   Replace `/concerto` with path of your choice.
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