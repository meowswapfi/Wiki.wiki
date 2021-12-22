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