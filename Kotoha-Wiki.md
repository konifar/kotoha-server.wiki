# Railsプロジェクト作成
プロジェクト構成は以下とほぼ同じ。

[Rails4でheroku Pushまでの詳細手順 [Haml/bootstrap 3.0/postgresql or MySQL]](http://morizyun.github.io/blog/heroku-rails4-postgresql-introduction/)


# テーブル構成

## phrases
| Column | Type | Index | NotNull | Default | MaxLength |
|:--:|:--:|:--:|:--:|:--:|:--:|
| text | string | * | * |  | 140 |

## tags & taggings
Depends on [acts-as-taggable-on](https://github.com/mbleigh/acts-as-taggable-on)