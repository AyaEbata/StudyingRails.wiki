- `rake routes`でルーティングの確認
- validationをする時は、`models/`のやつに、
```Ruby
class User < ApplicationRecord
  validates :name, presence: true
  validates :email, presence: true, uniqueness: true
end
```
みたいに書くらしいー
- `presence: true`で、値が入っている時に行けるようになる
- `uniqueness: true`で、ユニークにできる
- SQLiteの起動 `$ rails db`
    - [この辺とか](http://qiita.com/is0me/items/eb6677c3cb5ec956d038)
- テーブルを作る
    - `$ rails g model モデル名 フィールド:型`
    - 例: `$ rails g model Note title:string content:string`
    - （からの`$ rake db:migrate`）
    - 上記のコマンド打つと、`notes`ってゆーテーブルができる
    - 参考: http://qiita.com/zaru/items/cde2c46b6126867a1a64
- DBへの登録
    - http://morizyun.github.io/blog/active-record-rails-beginner-tutorial/
- `rails console`ってのがあるよ（なんか試しに打ってみるときとかに使えるってやつ…？？？
- ログイン機能をつけるための`devise`ってgemがあるよー
- `Gemfile`追加したら、`$ bundle install`