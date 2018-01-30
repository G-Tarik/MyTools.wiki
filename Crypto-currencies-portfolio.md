The script reads input data in JSON format from file "portfolio.txt".
Current profit/loss is calculated using live rates from exchanges.
Example of portfolio.txt content:  
```json
{
    "coins":{ 
             "REQ-ETH": {"usdPrice": 7.15,  
                         "price": 0.00053, 
                         "amount": 29.689, 
                         "exchange": "kucoin", 
                         "market": "eth"}, 
             "BTC-ZEN_1": {"usdPrice": 47.85, 
                         "price": 0.00354499, 
                         "amount": 14.063, 
                         "exchange": "bittrex", 
                         "market": "btc"}, 
             "BTC-ZEN_2": {"usdPrice": 37.5, 
                         "price": 0.002549, 
                         "amount": 10.6, 
                         "exchange": "bittrex", 
                         "market": "btc"} 

    } 
} 
```



