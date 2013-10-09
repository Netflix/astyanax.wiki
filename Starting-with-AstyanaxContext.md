# Using TOKEN_AWARE connection pool with a RING_DESCRIBE on seed hosts

```
           AstyanaxContext<Keyspace> ctx = new AstyanaxContext.Builder()
                    .forKeyspace("keyspaceName")
                    .withConnectionPoolConfiguration(new ConnectionPoolConfigurationImpl("myCPConfig")
                                                        .setSeeds(YOUR SEED HOST)
                                                        .setPort(YOUR CONN PORT))
                    .withAstyanaxConfiguration(new AstyanaxConfigurationImpl()
                                                .setConnectionPoolType(ConnectionPoolType.TOKEN_AWARE)
                                                .setDiscoveryType(NodeDiscoveryType.RING_DESCRIBE))
                    .buildKeyspace(ThriftFamilyFactory.getInstance());

            Keyspace ks = ctx.getClient();

            ctx.start();
```