# ＜Railsチュートリアルの各章が始められる状態を集めたリポジトリ＞  

https://github.com/yasslab/sample_apps

## 見る

* clone する  
git clone https://github.com/yasslab/sample_apps

## 動かす
### 動作環境の設定

* ch04のGemfileの編集  
ruby '2.0.0' をコメントアウト  

* コマンドライン  
cd ch04  
bundle install --without production  
rake db:migrate  

### 動かす  
* コマンドライン  
rails s

* nitrous.io  
Previewをクリック   
URLの後ろに表示したいパスを追加
　例）static_pages/home  
URLはch04/config/routes.rb 参照

# ＜デバック＞  
* Gemfileの編集 

  gem 'pry-rails'  
  gem 'byebug'  
  gem 'web-console'  
を追加   

例）  
group :development, :test do  
  gem 'sqlite3', '1.3.8'  
  gem 'rspec-rails', '2.13.1'  
  gem 'pry-rails'  
  gem 'byebug'  
  gem 'web-console'  
end  

* コマンドライン  
bundle install  

* app/controllers/static_pages_controller.rbの編集  
class StaticPagesController < ApplicationController  
  def home  
    hoge = "hoge"  
    binding.pry  
  end  

* コマンドライン  
rails s

* nitrous.io  
Previewをクリック   
URLの後ろにパスを追加
　static_pages/home 

* コマンドライン  
hogeと書くと、変数の値が表示される  

