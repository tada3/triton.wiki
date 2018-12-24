OpenWeatherMapの現在天気API（たぶん他のも）は `q=city_name,country_code` の形で国を指定することができる。しかし、一つの国に同じ名前の都市が複数あるときにどれが指定されるのか、そのルールについては特に記述されていない。例えばアメリカのRichmondで試して見ると次のようにカリフォルニアのRichmondの天気が返される。

https://api.openweathermap.org/data/2.5/weather?appid=e3fd219fa4ed7117d68e9fcbda3b298e&q=Richmond,US&units=metric

```
{
    "coord": {
        "lon": -122.35,
        "lat": 37.94
    },

   　　...

    "id": 5387428,
    "name": "Richmond",
    "cod": 200
}
```

国指定を見つけた時は、city_listを検索する前に、preferred_list テーブルを使って id を選択するロジックをやめるか変更するかしないといけないと思ったが結局同じ国に複数あるときはこのロジックが必要なのでそのままにする。
