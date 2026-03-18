

Trino reuses all of these components (storage, metastore, data organization specification) in Hive architecture except for the runtime.

![image](https://user-images.githubusercontent.com/7227589/204124866-5acc62c0-406d-4c6e-9111-183386e06bca.png)


# Getting start
[Getting start (Github)](https://github.com/bitsondatadev/trino-getting-started)
# vendor
- [Starburst](https://www.starburst.io/)
- IBM Cloud
  - IBM Data Fabric (lakehouse) query layer, connectors are conceptually derived from PrestoSQL

# History
Clarification: [PrestoDB vs PrestoSQL vs Trino](https://www.starburst.io/blog/prestodb-vs-prestosql/)
- Presto=PrestoDB
- Trino=PrestoSQL

[The genesis of Trino, formerly known as PrestoSQL, came about due to these slow Hive query conditions at Facebook back in 2012.](https://trino.io/blog/2020/10/20/intro-to-hive-connector.html)