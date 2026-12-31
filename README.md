# Philosophers

A C program about a classic problem: several philosophers share forks around a table, and nobody should die of hunger. It uses **threads** and **mutexes**.

## The problem

Each philosopher eats, sleeps and thinks. Eating needs two forks, but there is only one fork per philosopher, so they must share. If a philosopher waits too long without eating, the simulation stops.

## How to use it

```bash
make
./philo 5 800 200 200 7
```

| Argument | Example | Meaning |
|---|---|---|
| 1 | 5 | Number of philosophers |
| 2 | 800 | Time to die, in milliseconds |
| 3 | 200 | Time to eat |
| 4 | 200 | Time to sleep |
| 5 (optional) | 7 | Meals for each philosopher before the program stops |

Each line shows the time, the philosopher and the action:

```
200 2 is eating
300 3 is thinking
300 1 is thinking
310 1 died
```

## Examples

| Command | Result |
|---|---|
| `./philo 5 800 200 200 7` | Everyone eats 7 times and nobody dies |
| `./philo 4 310 200 100` | One philosopher dies |
| `./philo 1 800 200 200` | There is only one fork, so the philosopher dies |

## How it works

- Each philosopher is a thread.
- Each fork is a mutex, so two philosophers can't hold it at the same time.
- The program checks the time since each philosopher's last meal.
- Another mutex keeps the printed lines from mixing.

## Files

- `philo.c`: reads the arguments and starts the threads
- `life.c`: eating, sleeping and thinking
- `utils.c`: time, death check and helper functions
