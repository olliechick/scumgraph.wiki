The `Chart` object is used to represent the displayed chart ([example](https://user-images.githubusercontent.com/6047072/84731121-fa50dc00-afeb-11ea-873e-8ca3394b997a.png)).

```js
Chart: { 
  playerHistories: [
    ChartPlayerHistory: { 
      name: String, 
      series: [
        ChartScoreForRound: {
          name: Int,
          value: Int
        }
      ]
    }
  ]
  colours: [Int]
}
```