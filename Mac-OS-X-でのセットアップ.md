これは Mac OS X に siren をセットアップする手引です。

# 環境
- OS 10.11.6
- Xcode 7.3.1
- Open CASCADE 7.0.0
- siren (github 25 Aug. 2016版)

# 準備
- Xcode のインストール: AppStore から
- Xcode Command Line Tools のインストール:  ターミナルで、
> xcode-select --install 
- homebrew のインストール: http://brew.sh/index_ja.html 参照

# 手順
## Open CASCADE のインストール
まずは、バックエンドの幾何ライブラリである Open CASCADE を導入

    > brew tap homebrew/science 
    > brew install opencascade --without-extras 

--without-extras はドキュメントなどをインストールしないオプション。
ドキュメントはオンラインで最新版が見られるので、これがお勧め。

ソースコードが必要な場合、下のコマンドで展開されます。

    > brew unpack --patch opencascade

## siren のインストール
siren のインストール:

    > git clone https://github.com/mruby/mruby.git
    > cd mruby
    > vi mrbgems/default.gembox

(vi 以外のエディタでも良いが、以下を追加)

    conf.gem :github => "mattn/mruby-xquote"                         
    conf.gem :github => "matsumoto-r/mruby-sleep"                    
    conf.gem :github => "iij/mruby-io"                               
    conf.gem :github => "iij/mruby-regexp-pcre"                      
    conf.gem :github => "iij/mruby-require"                          
    conf.gem :github => "iij/mruby-dir"                              
    conf.gem :github => "iij/mruby-env"                              
    conf.gem :github => "dyama/mruby-siren"


次のコマンドは、途中でエラーで止まる。siren のソースを取得するため。

    > ruby minirake all

Open CASCADE のヘッダやライブラリの場所を指定

    > vi build/mrbgems/mruby-siren/mrbgem.rake

下の部分を次のように変更

    # define path  
    occt_libpaths = [ '/usr/local/opt/opencascade/lib' ]
    occt_incpaths = [ '/usr/local/opt/opencascade/include/opencascade' ]

もう一度 minirake

    > ruby minirake all

bin/ 以下にバイナリが生成される。

# サンプル・テストなど
- サンプルの所在:  mruby/build/mrbgems/mruby-siren/examples
- WebGLを使った viewer の所在: mruby/build/mrbgems/mruby-siren/examples/view  
  
    > bin/mruby build/mrbgems/mruby-siren/examples/tree.rb 
    > bin/mruby build/mrbgems/mruby-siren/examples/view/brep2js.rb build/mrbgems/mruby-siren/examples/tree.brep 
    > open build/mrbgems/mruby-siren/examples/view/siren-viewer.html 


