# 横田さんへ
`$ git clone https://github.com/lion-san/nofoodloss_rails.git`  
`$ cd nofoodloss_rails`  
`$ bundle install --without production`  
`$ bundle update  `  
`$ bundle install  `  
`$ rails generate rspec:install  `  

##テーブルの作成
`$ rake db:migrate  `  

##テストデータの作成とテーブルの一部再作成
`$ rake db:drop  `  
`$ rake db:migrate  `  
`$ rake db:populate  ` 

##Herokuでのセットアップ作業
`$ heroku rake db:migrate  ` 

##PreCompileのクリーン
`$ rake assets:clobber  ` 
#参照
  http://gascar-shunt.tumblr.com/post/65236279971/rails-4-bootstrap-3-glyphicon