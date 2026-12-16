# market-data

바이낸스 USDⓈ-M 무기한 선물·현물 공개 데이터 (서버가 4시간마다 자동 업데이트). 모든 시간은 UTC 밀리초.

| 폴더 | 내용 | 기간 |
|---|---|---|
| `klines/{SYMBOL}/{15m,1h,4h,1d}/{YYYY}.csv` | open_time, OHLC, volume, quote_volume, trades, taker_buy_base, taker_buy_quote (마감된 봉만) | 2019-09 ~ |
| `premium/{SYMBOL}/1h/{YYYY}.csv` | 프리미엄 지수 1시간봉 (선물-현물 괴리) | 2019-09 ~ |
| `funding/{SYMBOL}/{YYYY}.csv` | 펀딩비 | 2019-09 ~ |
| `spot/{SYMBOL}/{1h,4h,1d}/{YYYY}.csv` | 현물 캔들 (선물 klines와 같은 열) | 2017-08 ~ (상장일부터) |
| `derivs/{SYMBOL}/{open_interest,global_long_short,top_position_ratio,taker_ratio}/{YYYY}.csv` | 1시간 단위 | 수집 시작일 ~ (바이낸스는 최근 30일만 제공) |

심볼: BTCUSDT, ETHUSDT, SOLUSDT, XRPUSDT, BNBUSDT, DOGEUSDT
