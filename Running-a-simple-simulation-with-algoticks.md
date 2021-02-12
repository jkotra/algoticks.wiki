1. [Build algoticks](https://github.com/jkotra/algoticks#building) from source (or) download the latest binary from [releases](https://github.com/jkotra/algoticks/releases).
2. you will need tick data for the simulation, the default provided `TSLA.csv` is too short, let's choose Ford Motor Company (`F`). Download maximum possible data [from Yahoo finance](https://in.finance.yahoo.com/quote/F/history?period1=76204800&period2=1613088000&interval=1d&filter=history&frequency=1d&includeAdjustedClose=true).
3. Move the downloaded data into algoticks directory.
4. we can configure the simulation settings by editing `config.json`:

```json
{
    "algo": "algorithms/Reds.so",
    "datasource": "example.csv",
    "symbol": "EXAMPLE",
    "candles": 3,
    "interval": 0,

    "quantity": 100,
    "target": 5,
    "stoploss": 7,
    "is_training_sl": false,
    "trailing_sl_val": 1,
    
    "sliding": true,
    "intraday": false,
    "skip_header": true

}
```

for example, I configured mine in this way:

```json
{
    "algo": "algorithms/Reds.so",
    "datasource": "F.csv",
    "symbol": "F",
    "candles": 3,
    "interval": 0,

    "quantity": 100,
    "target": 0.50,
    "stoploss": 0.70,
    "is_training_sl": false,
    "trailing_sl_val": 1,
    
    "sliding": true,
    "intraday": false,
    "skip_header": true

}
```

5. run the program.

`./algoticks`

![](https://i.imgur.com/YlQmmpp.png)

6. Result will be stored in [`result.csv`](https://gist.github.com/jkotra/5ea4eadce43e8126cb26f139f79ca830)
