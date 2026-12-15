# xv6 Changes

This project extends the original xv6 kernel with additional locking mechanisms, lock statistics, and user-level tests.

## What I added

- **Sleep-lock ownership checking:** `releasesleep()` now verifies that the calling process owns the lock and panics otherwise. Added a system call and `test_sleeplock` program to exercise this check.
- **Spin-lock contention statistics:** Each spinlock records acquisition counts and total spins per CPU. The `getlockstat` system call reports the average spins per acquisition for `tickslock`; `locktest` creates contention and prints the results.
- **Reader-writer lock:** Added a sleep-based reader-writer lock that allows concurrent readers while excluding writers. Added system calls and `rwlock_test` to exercise concurrent reads and writes.
- **Priority lock (`plock`):** Added a kernel lock with a priority-ordered wait queue. When released, it wakes the waiting process with the highest priority. Added system calls and `plock_test` to test the hand-off.

## Added user programs

`test_sleeplock`, `locktest`, `rwlock_test`, and `plock_test`.

## Main files changed

The implementation primarily modified `sleeplock.c`, `spinlock.c/.h`, `sysproc.c`, `syscall.c/.h`, `user.h`, `usys.S`, `main.c`, with the new priority-lock implementation in `plock.c/.h`.
