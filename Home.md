#戸塚めぐりアプリの作り方

##1.プロジェクトを作る  
 $cordova create <App Name>  com.example.app “app”

##2.対応OSを決める
 $cd <App Name>  
 $cordova platform add android ios  
 
##3. GoogleMapを利用するための準備をする
 参考：https://code.google.com/apis/console/?noredirect#project:867507542052:access

##4. プラグインをインストールする
 $cordova plugin add org.apache.cordova.console  
 $cordova plugin add org.apache.cordova.device   
 $cordova plugin add org.apache.cordova.dialogs  
 $cordova plugin add org.apache.cordova.file  
 $cordova plugin add org.apache.cordova.file-transfer  
 $cordova plugin add org.apache.cordova.splashscreen  
 $cordova plugin add org.apache.cordova.statusbar  
 $cordova plugin add plugin.google.maps --variable API_KEY_FOR_ANDROID="YOUR_ANDROID_API_KEY_IS_HERE" --variable API_KEY_FOR_IOS=“YOUR_IOS_API_KEY_IS_HERE”

##5. ソースをダウンロードする
 $git clone https://github.com/masa8/totsuka_meguri.git
##6. ソースをコピーする  
 config.xml.defaultをコピーして、config.xmlに名前を変えて、コピーする  
 www/spot.json.defaultをコピーして、spot.jsonに名前を変えて、コピーする  
 www/libフォルダをコピーする  
 www/jsフォルダをコピーする  
 www/resフォルダをコピーする  
##7. ビルド、実行する
 $cordova build ios  
 $cordova run ios  

##史跡を追加する  
場所を決める    
タイトルを決める    
名前を決める  
経度・緯度を求める  
画像を配置する  
説明を決める  
