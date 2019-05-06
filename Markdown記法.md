| 記法名 | 書式 | 機能 |
| --- | --- | --- |
| 段落 | (行間に空行) | 文章に段落をつけます。 |
| 改行 | (行末に半角スペース2つ) | 行に改行をつけます。 |
| 見出し | # 見出し | 行を見出しにします。<br>＃の数で見出しレベルが変わります。 |
| 引用 | > 引用文 | 引用文にします。<br>>を重ねると多重引用になります。 |
| 斜体 | \*斜体* | テキストを斜体にします。 |
| 強調 | \**強調** | テキストを強調します。 |
| 斜体＆強調 | \*\*\*斜体＆強調*** | テキストを斜体にし、さらに強調します。 |
| 打ち消し線 | \~~打ち消し線~~ | テキストに打ち消し線をつけます。 |
| コード | \```コード``` | テキストをコード表示します。<br>空白や特殊文字もそのまま表示されます。 |
| インラインコード | \`コード` | テキストの一部をコード表示します。<br>空白や特殊文字もそのまま表示されます。 |
| リスト | - リスト1<br> - リスト2<br>- リスト3<br>* or + でも可 | テキストをリスト表示にします。<br>インデントにはタブを用います。 |
| 番号付きリスト | 1. リスト1<br>1. リスト2<br>1. リスト3  | テキストを番号付きリスト表示にします。<br>インデントにはタブを用います。 |
| 水平線 | ---<br>___ | 水平線を表示します。 |
| テーブル | \| 項目1 \| 項目2 \| 項目3 \|<br>\| ---- \| --- \| --- \|<br>\| 値1 \| 値2 \| 値3 \| | テーブルを表示します。<br>-は3つ以上であれば数は任意で決めることができます。<br>両端の\|は省略可能です。<br>:を用いることで値の位置を変更することができます。 |
| 自動リンク | \<URL> | URLのリンクを貼ります。<br>メールアドレスもリンク可能です。 |
| インラインリンク | \[テキスト](URL) | テキストにURLのリンクを貼ります。<br>メールアドレスもリンク可能です。 |
| 外部参照リンク | [テキスト][参照名]<br>[参照名]:URL | テキストに参照名を介してURLのリンクを貼ります。<br>メールアドレスもリンク可能です。 |
| 画像 | ![alt属性](画像のパス) | 画像を表示します。 |
| エスケープ | \ | 特殊文字をエスケープします。 |
#  
#### ■改行
文末に半角スペース×2  
#  
#### ■段落
半角スペース  
#  
#### ■ルーラー
**太いルーラー** `***` `---`、細いルーラー `#`  
***
---
#

#  
#### ■打消し
`~~test~~`  
~~test~~
#  
#### ■Code block
 
```
/```python  
/ def test_func():
/    print('call test_func')
/ 
/ test_func()
/```  
```
 
```python  
 def test_func():
    print('call test_func')
 
 test_func()
``` 
 
| Available   |||                                   |
|-------------|--------------|----------|-----------|
| Apache      | Bash         | C#       | C++       |
| CSS         | CoffeeScript | Diff     | HTML, XML |
| HTTP        | Ini          | JSON     | Java      |
| JavaScript  | Makefile     | Markdown | Nginx     |
| Objective-C | PHP          | Perl     | Python    |
| Ruby        | SQL          | Shell    | Session   |
#  
#### ■Task list
```
- [x] Finish my changes
- [ ] Push my commits to GitHub
- [ ] Open a pull request
```
- [x] Finish my changes
- [ ] Push my commits to GitHub
- [ ] Open a pull request
  
***
#### Link  
* [Markdown基本](https://cartman0.hatenablog.com/entry/2015/03/31/034758)  
* [絵文字 for Markdown](https://www.webfx.com/tools/emoji-cheat-sheet/)  
* [Github wiki](https://muziyoshiz.hatenablog.com/entry/2015/08/19/013124)
* [Github help](https://help.github.com/en/categories/writing-on-github)