# Philosophers

A C concurrency project from the 42 curriculum based on the dining philosophers problem. The simulation models philosophers competing for shared forks, eating, sleeping, and thinking under timing constraints.

## Concepts

- POSIX threads and mutex synchronization
- Shared resources and race conditions
- Deadlock and starvation prevention strategies
- Timing, lifecycle management, and error handling

## Build and run

Requirements: C compiler, GNU Make, and POSIX threads on a Unix-like system. The Makefile builds `philo`.

```bash
git clone https://github.com/hmeltaha/philosopher_42.git
cd philosopher_42
make
./philo 5 800 200 200 7
```

The standard 42 input format is:

```text
./philo number_of_philosophers time_to_die time_to_eat time_to_sleep [number_of_meals]
```

Times are specified in milliseconds. The optional last value sets a meal-count goal. Exact scheduling depends on the operating system and timing conditions.

## Source structure

- `src/` – simulation, initialization, thread handling, and utilities
- `makefile` – compilation and linking with pthreads

This is an educational systems programming exercise, not a production synchronization library.
