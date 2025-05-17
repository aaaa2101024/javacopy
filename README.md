# javacopyコマンド
## 概要
javaファイルの実行結果を勝手にコピーしてくれるコマンドです. オプションでコンパイルもするよ

## 仕様
### 動作環境
- Debian系Linux Bashを使ってるなら動く...のかも?
- xlipコマンドのダウンロード
```bash
sudo apt update
sudo apt upgrade
sudo apt install xclip
```

### コマンドの中身
以下のコマンドで, 実行結果をコピーできるけど...めんどくさい
```bash
java (classname) | xclip -selection clipboard 
```
ついでに`javac *.java`も勝手にやってくれるとうれしいのでオプションを括り付ける
一応比較できるように実行結果を出力するオプションをつけた一品

### 使い方
```
javacopy (拡張子なしのファイル名)
```
`Main.java`とか指定するとエラーになります...

### オプション
- `-c`
  - 今いるフォルダ階層の全てのjavaファイルをコンパイルします. つまり, `javac *.java`を行います. 
- `-r`
  - コピーするだけでなく出力も行ってくれます. 出力を確認しながらコピーする場合に使ってください. 

## 使用例

Main.java
```java
public class Main {
    public static void main(String[] args) {
        for (int i = 0; i < 5; i++) {
            System.out.println(i);
        }
    }
}
```

コマンド
```bash
javacopy Main -c -r
```
ターミナル
```bash
$ javacopy Main -c -r
0
1
2
3
4
出力結果をコピーしました
```
コピー内容
```txt
0
1
2
3
4
```