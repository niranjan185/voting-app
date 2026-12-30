# Phone brand poll

A single-page PHP poll for Apple, Samsung, Xiaomi, Moto and BBK. [The PHP page](index.php) handles form submissions and stores the totals in a local text file.

## Run locally

Install PHP with its command-line tools and start a development server in a writable copy of the repository.

```sh
php -S 127.0.0.1:8000
```

Visit [the poll](http://127.0.0.1:8000/), cast a vote and inspect `votes.txt`. The first visit creates the file with zero counts.

## Storage limits

The app reads and rewrites the tally on each vote. Simultaneous submissions can overwrite each other. Use this as a storage demonstration and keep the server local.
