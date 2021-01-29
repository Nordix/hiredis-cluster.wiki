
### Sync
- redisClusterCommand(ctx, str)
- redisClusterGetReply(ctx, reply);

### Pipeline:
- redisClusterAppendCommand(ctx, str)
- redisClusterGetReply(ctx, reply);

### Async:
- redisClusterAsyncCommand(ctx, reply_fn, privdata, str)
- call to reply_fn(ctx, reply, privdata)

