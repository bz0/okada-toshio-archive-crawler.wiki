# 岡田斗司夫アーカイブクローラ

[岡田斗司夫アーカイブ](https://epbot.site/ )のニコ生テキスト・講演等テキストをスクレイピングするツールです。  
スクレイピングするためには、岡田斗司夫アーカイブに入会する必要があります。  
 

※個人利用の範疇でお願い致します

## 準備

/app直下に.envファイルを作成しログイン情報を設定して下さい

```
EMAIL=xxxx
PASSWORD=xxxx
```

composerインストール  

```
$ composer install
```

テーブルの作成

```
-- okadatoshioarchive.articles definition

CREATE TABLE `articles` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `title` text NOT NULL,
  `slug` varchar(128) NOT NULL,
  `body_text` mediumtext,
  `body_html` mediumtext,
  `created_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  UNIQUE KEY `articles_slug_IDX` (`slug`) USING BTREE
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```