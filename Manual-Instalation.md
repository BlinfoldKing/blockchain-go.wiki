this project actually consist of 2 separate repository:
the [pool](https://github.com/BlinfoldKing/blockchain-go-pool) and the [node](https://github.com/BlinfoldKing/blockchain-go-node)

each of that repo have different role that explained (here)[] but to run the system is quite simple all you need is to create a `.env` file containing a config for each repo folder as seen below:

```
// .env for node repo
SELF_URL=localhost:9000
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_NAME=postgres
DB_PASSWORD=secret

PORT=9000
```


```
// .env for pool repo
SELF_URL=localhost:9000
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_NAME=postgres
DB_PASSWORD=secret

PORT=9000
```

you need to have postgres and redis installed and running beforehand and all you need to do is go to each folder and run `go run .` command