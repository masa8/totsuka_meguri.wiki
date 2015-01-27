#戸塚めぐりアプリの作り方

##プロジェクトを作る  
cordova create <App Name>  com.example.app “app”

##対応OSを決める
cd <App Name>
cordova platform add android iOS
##GoogleMapを利用するための準備をする
https://code.google.com/apis/console/?noredirect#project:867507542052:access
AIzaSyBl3i0d7S3eEM64C2By-WuE8dla2oTK-I0
masashimomatsu.otomap.kanagawa

##プラグインをインストールする
cordova plugin add plugin.google.maps --variable API_KEY_FOR_ANDROID="YOUR_ANDROID_API_KEY_IS_HERE" --variable API_KEY_FOR_IOS=“YOUR_IOS_API_KEY_IS_HERE”

##ソースをダウンロードする
git clone https://github.com/masa8/totsuka_meguri.git
##ソースをコピーする
##ビルド、実行する
cordova build iOS
cordova run ios

##史跡を追加する  
タイトル  
名前  
位置  
画像  
説明  
行き方  

