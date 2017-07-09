# lock

## Description

Utilities for verifying concurrent locking integrity.

## Commands

- [stress-test](#stress-test)
- [verify-server](#verify-server)

---------------------------------

# stress-test

### Name

`lock-stress-test` - Simple tool that forever acquires and releases a lock using a specific LockFactory.

### Synopsis

```
dotnet lucene-cli.dll lock stress-test <ID> <VERIFIER_HOST> <VERIFIER_PORT> <LOCK_FACTORY_TYPE> <LOCK_DIRECTORY> <SLEEP_TIME_MS> <TRIES> [?|-h|--help]
```

### Description

You should run multiple instances of this process, each with its own unique ID, and each pointing to the same lock directory, to verify that locking is working correctly. Make sure you are first running [verify-server](#verify-server).

### Arguments

`ID`

An integer from 0 - 255 (should be unique for test process).

`VERIFIER_HOST`

Hostname or IP address that [verify-server](#verify-server) is listening on.

`VERIFIER_PORT`

Port that [verify-server](#verify-server) is listening on.

`LOCK_FACTORY_TYPE`

The primary LockFactory implementation that we will use.

`LOCK_DIRECTORY`

The path to the lock directory (only utilized if `LOCK_FACTORY_TYPE` is set to SimpleFSLockFactory or NativeFSLockFactory).

`SLEEP_TIME_MS`

Milliseconds to pause between each lock obtain/release.

`TRIES`

Number of locking tries.

### Options

`?|-h|--help`

Prints out a short help for the command.

### Example

`dotnet lucene-cli.dll lock stress-test 3 127.0.0.4 54464 NativeFSLockFactory F:\temp 50 10`

---------------------------------

# verify-server

### Name

`lock-verify-server` - Server that must be running when you use VerifyingLockFactory (or [stress-test](#stress-test)).

### Synopsis

```
dotnet lucene-cli.dll lock verify-server <IP_HOSTNAME> <MAX_CLIENTS> [?|-h|--help]
```

### Description

This server simply verifies that at most one process holds the lock at a time.

### Arguments

`IP_HOSTNAME`

Hostname or IP address that [verify-server](#verify-server) will listen on.

`MAX_CLIENTS`

The maximum number of connected clients.

### Options

`?|-h|--help`

Prints out a short help for the command.

### Example

`dotnet lucene-cli.dll lock verify-server 127.0.0.4 100`

