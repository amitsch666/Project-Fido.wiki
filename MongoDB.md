MongoDB is installed independently of NodeJS/npm installation. For the most up-to-date installation steps, refer to [official documentation](https://docs.mongodb.com/v3.0/tutorial/install-mongodb-on-ubuntu/).

# Table of Contents

[MongoDB Installation](https://github.com/amitsch666/Project-Fido/wiki/MongoDB/_edit#mongodb-installation)

[Starting the MongoDB Daemon](https://github.com/amitsch666/Project-Fido/wiki/MongoDB/_edit#starting-the-mongodb-daemon)

[Killing the MongoDB Daemon](https://github.com/amitsch666/Project-Fido/wiki/MongoDB/_edit#killing-the-mongodb-daemon)

[Starting Mongo Shell](https://github.com/amitsch666/Project-Fido/wiki/MongoDB/_edit#starting-mongodb-daemon)

# MongoDB Installation

Following instructions assume the system is running Ubuntu 16.04. The process may or may not be different for other versions/builds.

1. **Import the public key used by the package management system**

    `sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10`
2. **Create a list file for MongoDB**

    `echo "deb http://repo.mongodb.org/apt/ubuntu trusty/mongodb-org/3.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.0.list`
3. **Reload local package database**.

    `sudo apt-get update`
4. **Install the MongoDB packages**

    `sudo apt-get install -y mongodb-org`
5. **Edit `mongod.conf` (only for development; more configurations needed for production)**

    Open file in `vim` editor

    `sudo vim /etc/mongod.conf`

    Enter edit mode

    `i`

    Comment out the entire `systemLog` block by adding `#` to each line

    change `storage dbPath` to `/home/ubuntu/data/db`

    Save file and exit editor

    `<esc>`

    `:wq`

6. **Create storage directory**

    `mkdir -p ~/data/db`
# Starting the MongoDB Daemon

Run the `mongod` command as `sudo`

`sudo mongod --config /etc/mongod.conf`
# Killing the MongoDB Daemon

You might want to kill an already-running daemon if starting one throws an error saying an instance is already running.

1. **List out all running MongoDB processes**

    `ps auxwww | grep mongod`
2. **Kill all MongoDB processes**

    `sudo kill <mongod process ID>`


# Starting Mongo Shell
  Open a second terminal window because the MongoDB daemon is already running in the current one and issue the `mongo` command

  `mongo`