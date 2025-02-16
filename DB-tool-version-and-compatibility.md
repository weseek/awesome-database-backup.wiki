# Database Backup Tool Documentation

## Docker Image Tagging Policy

Our Docker images follow a specific tagging convention to ensure versioning flexibility:

### Basic Image/Tag Format
```
awesome-{db-type}-backup:{version}[-{db-type}-{db-version}]
```

### Version Tagging Examples
When awesome-mongodb-backup (AMB) v1.2.3 is released:

1. awesome-mongodb-backup Version-based Tags
- `latest` - Latest version
- `1` - Major version specification
- `1.2` - Minor version specification
- `1.2.3` - Patch version specification

2. DB Tool Version Tags
- `1.2.3-mongodb-100.5.4` - Specific AMB version and DB tool versions
- `mongodb-100.5.4` - Specific DB tool version (latest AMB version)
- `mongodb-100.5.4-1` - DB tool version with major AMB version
- `mongodb-100.5.4-1.2` - DB tool version with minor AMB version

## Tag Usage Scenarios

1. **Latest Version Usage**
   - Tag: `latest`
   - Use Case: Development environments requiring the newest features

2. **Stable Version Usage**
   - Tag: `1` or `1.2`
   - Use Case: Production environments where stability is priority

3. **Fixed Version Requirements**
   - Tag: `1.2.3` or `1.2.3-mongodb-100.5.4`
   - Use Case: Production environments requiring reproducibility

4. **Specific DB Tool Version Requirements**
   - Tag: `mongodb-100.5.4` or `mongodb-100.5.4-1.2`
   - Use Case: Environments requiring strict database compatibility

## Database Compatibility References

Refer to the following official documentation for database compatibility:

### MariaDB
- [MariaDB vs MySQL Compatibility](https://mariadb.com/kb/en/mariadb-vs-mysql-compatibility/)

### MongoDB
- [Product Compatibility Matrix](https://www.mongodb.com/resources/products/compatibilities/compatibility)
- [Driver Compatibility](https://www.mongodb.com/docs/drivers/about-compatibility/)
- [Support Lifecycle](https://www.mongodb.com/legal/support-policy/lifecycles)
- [Database Tools Changelog](https://www.mongodb.com/docs/database-tools/release-notes/database-tools-changelog/)

### PostgreSQL
- [Version Support Policy](https://www.postgresql.org/support/versioning/) ([Re: compatibility matrix between client and server](https://www.postgresql.org/message-id/f16255ccf97b1fec2b4d33eaf967973b0ed97abd.camel%40cybertec.at))