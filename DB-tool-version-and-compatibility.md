## DB tool version and Docker tag

You can see the version of the tools included in the awesome-database-backup container by [Releases](https://github.com/weseek/awesome-database-backup/releases).

When awesome-database-backup is released, several Docker images will be released for each of the multiple DB tool versions.

For example, when awesome-mongodb-backup (AMB) version 1.2.3 is released, some images contains the version 100.5.4, 100.6.1, 100.7.5, 100.8.0, 100.9.5, 100.10.0 of MongoDB Tools are released.

| Docker image | Description |
| --- | --- |
|awesome-mongodb-backup:1.2.3-mongodb-100.5.4| version 1.2.3 of AMB and version 100.5.4 of MongoDB Tools |
|awesome-mongodb-backup:1.2.3-mongodb-100.6.1| version 1.2.3 of AMB and version 100.6.1 of MongoDB Tools |
|awesome-mongodb-backup:1.2.3-mongodb-100.7.5| version 1.2.3 of AMB and version 100.7.5 of MongoDB Tools |
|awesome-mongodb-backup:1.2.3-mongodb-100.8.0| version 1.2.3 of AMB and version 100.8.0 of MongoDB Tools |
|awesome-mongodb-backup:1.2.3-mongodb-100.9.5| version 1.2.3 of AMB and version 100.9.5 of MongoDB Tools |
|awesome-mongodb-backup:1.2.3-mongodb-100.10.0| version 1.2.3 of AMB and version 100.10.0 of MongoDB Tools|


### Use case of Docker tag

The image tag for awesome-database-backup (ADB) will be available to specify the latest within the major version and the latest within the minor version.
There will also be a specified version of DB tools that can be used to specify the latest, the latest within the major version, and the latest within the minor version.
You can set the necessary tags by referring to the description.

For example, when awesome-mongodb-backup (AMB) version 1.2.3 is released, the followings tags are released.

| Image | Description |
| --- | --- |
|awesome-mongodb-backup:latest                | latest version of awesome-mongodb-backup and latest version of DB tool|
| awesome-mongodb-backup:1                     | specified major version of awesome-mongodb-backup and latest version of DB tool|
|awesome-mongodb-backup:1.2                   | specified minor version of awesome-mongodb-backup and latest version of DB tool|
|awesome-mongodb-backup:1.2.3                 | specified patch version of awesome-mongodb-backup and latest version of DB tool|
|awesome-mongodb-backup:1.2.3-mongodb-100.5.4 | specified patch version of awesome-mongodb-backup and latest version of DB tool (except when DB tool version does not exist)|
|awesome-mongodb-backup:mongodb-100.5.4       | specified version of DB tool version and latest version of awesome-mongodb-backup (except when DB tool version does not exist)|
|awesome-mongodb-backup:mongodb-100.5.4-1     | specified version of DB tool version and major version of awesome-mongodb-backup (except when DB tool version does not exist)|
|awesome-mongodb-backup:mongodb-100.5.4-1.2   | specified version of DB tool version and minor version of awesome-mongodb-backup (except when DB tool version does not exist)|

# DB tool and server compatibility

For DB client and server compatibility, please refer to the respective official sites.

- MariaDB
    - https://mariadb.com/kb/en/mariadb-vs-mysql-compatibility/
- MongoDB
    - https://www.mongodb.com/resources/products/compatibilities/compatibility
    - https://www.mongodb.com/docs/drivers/about-compatibility/
    - https://www.mongodb.com/legal/support-policy/lifecycles
    - MongoDB tool and server compatibility
        - https://www.mongodb.com/docs/database-tools/release-notes/database-tools-changelog/
- PostgreSQL
    - https://www.postgresql.org/support/versioning/ (ref. https://www.postgresql.org/message-id/f16255ccf97b1fec2b4d33eaf967973b0ed97abd.camel%40cybertec.at)

