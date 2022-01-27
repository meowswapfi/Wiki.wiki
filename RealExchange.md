This page describes a method that allows you to get data about the result of the tokens exchange on MeowSwap exchange.

# Info about estimated result of the exchange

`https://api.meowswap.fi/?method=Exchange.RealExchange`

### Request

Below is an example of a token exchange request.

```JSON
{
	"id": 1,
	"method": "Exchange.RealExchange",
	"jsonrpc": "2.0",
	"params": {
		"pair": "addr1q986slz3la092el6990hjetfpw5eygnv0ydyqkmssvn5y3ds9tpmq8lmdx5rcj0kh45xs2yrpfhz00l2zutzpva4av5q8a9ayx",
		"from": "ADA",
		"to": "1dd1a7dde0e1e82761325ee5f4719d0d4b7c24dfba77d9bee01eed4b4d454f57",
		"quantity": 5
	}
}
```

1. `pairs` - which pair will be exchanged
2. `from` - what will be sent
3. `to ` - what will be received
4. `quantity` - amount of tokens to be sent

### Response

The result of this request will be JSON

```JSON
{
	"jsonrpc": "2.0",
	"id": 1,
	"method": "Exchange.RealExchange",
	"result": {
		"exchangeRate": 1.3485083520726344,
		"cardanoFee": 0.20000000000000001,
		"cashback": 2.0000006790065261,
		"exchangeFee": 0.0083999999999999995,
		"exchangeQuantity": 3.7644949999999953
	}
}
```

1. `exchangeRate` - exchange rate
2. `cardanoFee` - estimated fee of the Cardano network
3. `cashback` - how many tokens will be returned to you.*
4. `exchangeFee` - the commission that the exchange takes
5. `exchangeQuantity` - how many tokens will you receive

***

 * - Cardano requires that each token transaction sends a certain amount of ADA. We accept this value as 2 ADA.

