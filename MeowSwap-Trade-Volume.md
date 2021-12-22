This page describes a method for get the trading volume for an MeowSwap exchange.

# Info about all pairs

`https://api.meowswap.fi/?method=Info.GetAllVolume`

The result of this request will be JSON

```JSON
{
	"pairs": [{
		"pairName": "MEOW/ADA",
		"volume24h": 213763.986123,
		"volumeCur": "MEOW",
		"price": 1.127086,
		"priceCur": "ADA"
	}]
}
```

1. `pairs` - an array describing all active pairs
2. `pairName` - Pair name consisting of currency identifiers. The ticker value is taken as the identifier for the token, for the ADA using special value ADA
3. `volume24h` - trading volume in the last 24 hours
4. `volumeCur` - currency in which the trading volume is indicated
5. `price` - current exchange rate
6. `priceCur ` - currency in which theexchange rate is indicated
