# Philosophers — dining philosophers in C

An implementation of the classic dining-philosophers problem in C (`main.c`, `init.c`, `action.c`, `start_philo.c`), built around threads and mutexes.

## What I learned

- POSIX threads (`pthread`)
- Mutexes, race conditions and deadlock avoidance
- Timing and simulation loops in C

## Build & run

```bash
make
./philo <number_of_philosophers> <time_to_die> <time_to_eat> <time_to_sleep> [number_of_times_each_philosopher_must_eat]
```


## About

A [1337 Coding School](https://1337.ma) (42 Network) project by Oussama Alaoui Chrifi.

## License

MIT — see [LICENSE](LICENSE).
