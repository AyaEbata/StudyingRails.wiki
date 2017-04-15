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