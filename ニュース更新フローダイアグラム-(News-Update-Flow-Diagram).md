* [ニュース更新フローダイアグラム（日本語）](#jp)  
* [News Update Flow Diagram (English)](#en)

## <a name="jp">ニュース更新フローダイアグラム</a>
```
千葉県 新着情報 RSS
 https://www.pref.chiba.lg.jp/homepage/shinchaku/shinchaku.xml
          +
          |
          | 入力
          |
          v
news-updater @github action workflows/update-news.yml
 [repo](https://git.io/JJEgb)
          +
          |
          | 出力
          |
          v
data/news.json
          ^
          |
          | フロントエンドの読み込み
          |
          +
pages/news.vue
```

## <a name="en">News Update Flow Diagram</a>
```
Chiba_Ken's News RSS
 https://www.pref.chiba.lg.jp/homepage/shinchaku/shinchaku.xml
          +
          |
          | source
          |
          v
news-updater @github action workflows/update-news.yml
 [repo](https://git.io/JJEgb)
          +
          |
          | destination
          |
          v
data/news.json
          ^
          |
          | frontend's load
          |
          +
pages/news.vue
```