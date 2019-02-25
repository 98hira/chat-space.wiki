## Railsの7つのアクション


```
routes.rb
Rails.application.routes.draw do
  resources :hoge
end
```
と書いた時の`rake routes`の結果は以下のようになる。

| Prefix    | Verb   | URI                       | Pattern      |
| --------- | ------ | ------------------------- | ------------ |
|hoge_index | GET    | /hoge(.:format)           | hoge#index   |
|           | POST   | /hoge(.:format)           | hoge#create  |
| new_hoge  | GET    | /hoge/new(.:format)       | hoge#new     |
|edit_hoge  | GET    | /hoge/:id/edit(.:format)  | hoge#edit    |
|     hoge  | GET    | /hoge/:id(.:format)       | hoge#show    |
|           | PATCH  | /hoge/:id(.:format)       | hoge#update  |
|           | PUT    | /hoge/:id(.:format)       | hoge#update  |
|           | DELETE | /hoge/:id(.:format)       | hoge#destroy |

