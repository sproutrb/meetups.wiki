### 4.1動機

app/helpers/application_helper.rb　を新規で作成する  
<pre>
module ApplicationHelper
  # ページごとの完全なタイトルを返します。
  def full_title(page_title)
    base_title = "Ruby on Rails Tutorial Sample App"
    if page_title.empty?
      base_title
    else
      "#{base_title} | #{page_title}"
    end
  end
end
</pre>

app/views/layouts/application.html.erb　の編集  
 http://railstutorial.jp/chapters/rails-flavored-ruby?version=4.0#top  
 のリスト4.3  

app/views/static_pages/home.html.erb　の編集  
 http://railstutorial.jp/chapters/rails-flavored-ruby?version=4.0#top  
 のリスト4.5

$ rails s　←実行  
nitrous.ioの「Preview」→「Port3000」  
URLの最後に　/static_pages/home　を追加しEnter  
$ ctrl + C ←実行の終了  

### 4.6 演習

今回はパス