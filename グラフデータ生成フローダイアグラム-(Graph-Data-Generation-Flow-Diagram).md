* [グラフデータ生成フローダイアグラム（日本語）](#jp)  
* [Graph Data Generation Flow Diagram (English)](#en)

## <a name="jp">グラフデータ生成フローダイアグラム [(pull)](https://git.io/JJ4sb)</a>
```
  千葉県 感染者数等の詳細データ（エクセル）
   https://www.pref.chiba.lg.jp/shippei/press/2019/documents/chiba_corona_data.xlsx
            +
            |
            | 入力
            |
            v
  covid19-chiba-tools @aws lamda
   [repo](https://git.io/JJ4sV)
            +
            |
            | 出力
            |
            v
  DataPub.json
   https://covid19chiba.s3-ap-northeast-1.amazonaws.com/DataPub.json
            ^
            |
            | フロントエンドの読み込み
            |
            +
  pages/index.vue/default/mounted()/axios.get()
```

## <a name="en">Graph Data Generation Flow Diagram [(pull)](https://git.io/JJ4sb)</a>
```
  Chiba_Ken's Excel file of "Detailed data on the number of infected people"
   https://www.pref.chiba.lg.jp/shippei/press/2019/documents/chiba_corona_data.xlsx
            +
            |
            | source
            |
            v
  covid19-chiba-tools @aws lamda
   [repo](https://git.io/JJ4sV)
            +
            |
            | destination
            |
            v
  DataPub.json
   https://covid19chiba.s3-ap-northeast-1.amazonaws.com/DataPub.json
            ^
            |
            | frontend's load
            |
            +
  pages/index.vue/default/mounted()/axios.get()
```