# mruby 1.2.0 リリース
mruby 1.2.0 がリリースされました。  

多くの改善が行われ、より洗練された mruby 1.2.0 を是非お試し下さい。


## mruby 1.1.0 からの変更点
- コンパイラ、テストのmrbgem化  
mrubyコンパイラ(mrbc)とテスト(mrbtest)がmrbgem化され、クロスコンパイルの負荷が減少しました。また、libmruby.aのサイズも縮小されました。

- コンパイル時のエンディアン指定機能追加  
mrubyコンパイラ(mrbc)にコンパイルスイッチ -E/e が追加されました。  
実行環境のエンディアンに合わせたmrubyバイナリを出力することで、mrubyアプリケーションの実行速度を向上させることが可能です。  
**-E**でビッグエンディアン、**-e**でリトルエンディアンのmrubyバイナリが出力されます。   

- ライブラリ拡張方式の改善  
mgem-list からのmrbgem読み込みに対応しました。また、git上のmrbgemを利用する場合に、サブモジュールを再帰的に取得できるよう改善しました。

- UTF-8対応  
mrubyコアがUTF-8対応されました。mrubyのコンパイル時に**MRB_UTF8_STRING**を有効にすることでUTF-8エンコーディング対応されます。

- メソッドの追加
 - Hash#rehash
 - Module#prepend - Ruby2.0の機能を一部実装しました。
 - String#freeze
 - String#insert
 - String#ljust
 - String#prepend
 - String#upto
 - String#setbyte, String#byteslice - 文字列をバイト列として扱いやすくなりました。

- メソッドの改善
 - String#[] のfloat対応
 - Array#index のブロック対応
 - String#[]= の3つめの引数に対応


- C APIの追加
 - mrb_fiber_resume()
 - mrb_gc_register()
 - mrb_gc_unregister()

- ドキュメントの充実  
YARDによるドキュメントが整備されドキュメントが充実しました。

- 正規表現リテラル //n, //u の対応

- ベンチマーク追加  
MRIのベンチマークの一部が使用できるようなりました。

- バグフィックス  
多くのバグが修正されました。
