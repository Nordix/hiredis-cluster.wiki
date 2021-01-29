## Send a single key command
A command that should be handled by a single node, owning the slot that represent the key.

Examples:
```
SET key val
GET key
```

## Send a multi key command
A command that contain multiple keys that might be handled by a multiple nodes.

Examples:
```
MSET key1 val key2 val`
```

## Send a command to all nodes

Examples:
```
SCRIPT LOAD
```

## Send a command to all master nodes (needed?)

## Send a command to all slave nodes (needed?)

## Send a command without key to a single node

Examples:
```
MULTI
EXEC
```

