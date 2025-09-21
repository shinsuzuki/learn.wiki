# sample-1

```ruby
#----------------------------------------------------------------------------- sample.rb
# -*- coding: utf-8 -*-

=begin
--------------------------------------------------------------------------------
 sample.rb - ruby.1.92
--------------------------------------------------------------------------------
=end

p Time.now.strftime("%Y/%m/%d:%H:%M:%S")
#------------------------------------------------------------------------------- 文字列
#文字列結合
puts()

#文字列を整数に変換
puts("999".to_i()) 

#文字列を少数に変換
puts("99.9".to_f())

#大文字小文字に合わせる
p "abCdefG".upcase()
p "abCdefG".downcase()

#部分文字列を取得
puts "abcdefg"[0..2]
puts "abcdefg".slice(0,3)

#文字列の先頭と末尾の空白を削除
puts "  aaabbb  ".strip()

#指定したパターンにマッチする部分を置換
puts "Apple Banana Apple Orange".sub("Apple", "Pine")
puts "Apple Banana Apple Orange".gsub("Apple", "Pine")

#任意の文字列の位置を求める
puts "Apple Banana Apple Orange".index("Banana").to_s
puts "Apple Banana Apple Orange".rindex("Apple").to_s

#含まれているかを確認
p "ABCDEFG".include?("EFG")
p "ABCDEFG".include?("XYZ")

#末端の改行を削除
s = "HelloWorld\r\n"
p s
p s.chomp()

#マッチする複数のデータを取得
datas = "abc123abc456abc789".scan(/\d{3}/);
puts(datas);




#------------------------------------------------------------------------------- 制御文
puts("--------------------> 制御文")

#if
puts("----> if");
if_a_v =2;

if if_a_v == 1
  puts("if_a_v == 1")
elsif if_a_v == 2
  puts("if_a_v == 2")
end

#case
puts("----> case");
case if_a_v
when 1
  puts("if_a_v==1");
when 2
  puts("if_a_v==2");
end 

#for
puts("----> for");
for i in 5.times
  puts(i);
end

#while
puts("----> while");
count=0;
while count < 5
  puts(count);
  count+=1;
end

#Array.each
puts("----> Array.each");
datas = [11,22,33,44,55];  
datas.each do |data|
  puts(data);
end


#times
puts("----> times");
5.times() do |i|
  puts(i);
end




#------------------------------------------------------------------------------- 基本
puts("--------------------> 基本")

#文字列長
puts("----> 文字列長(length)")
p "あいうえおavc".length()

#イテレータ
puts "イテレータ"
(1..10).each do |i|
  puts i.to_s
end

#配列
puts("----> 配列")
array = ["aaa","bbb","ccc"]
array.each do |a|
  puts a
end

#each_with_index
puts("----> each_with_index")
array.each_with_index do |item, index|
  p [index, item]  
end

#結合
puts("----> 結合")
puts array.join("+")

#配列同士の結合
puts("----> 配列同士の結合")
pa1 = [1,2,3,4]
pa2 = [4,5,6]
p pa1.concat(pa2)

#配列の和、積をとる
puts("----> 配列の和、積")
pa1 = [1,2,3,4]
p pa1 | pa2
p pa1 & pa2

#末尾に追加  
puts("----> 末尾に追加")
str_arr = []
str_arr.push("data1");  
str_arr.push("data2");
str_arr.push("data3");
puts(str_arr.join(","));
  
#サイズ
puts("----> 配列のサイズ")
puts(str_arr.length());

#末尾を取り出す
puts("----> 末尾を取り出す")
str_arr.pop();
puts(str_arr.join(","));
  
#先頭に追加
puts("----> 先頭に追加")
str_arr.unshift("data4");
puts(str_arr.join(","));
  
#先頭を取り出す
puts("----> 先頭を取り出す")
str_arr.shift();
puts(str_arr.join(","));
  
#ユニーク  
puts("----> ユニーク")
a = [1,2,3,4,5,1,2];
p a.uniq!()

#一致する要素を削除
puts("----> 一致する要素を削除")
a.delete(1)
p a

#map
puts("----> map");
p array.map{|d| "DATA_" + d}

#select
puts("----> select");
array2 = [1,2,3,4,5]
p array2.select{|d| d >=3}
  
#delete  
puts("----> delete");
array2 = [1,2,3,4,5]
p array2.delete_if{|d| d >=3}
  
#配列を探す
puts("----> 配列を探す");
array2 = [1,2,3,4,5]
p array2.index(3)
p array2.index(9)
    
#配列の各要素にブロックを実行し配列を作成
puts("----> 配列の各要素にブロックを実行し配列を作成");
a = [1,2,3,4,5,6,7]
b = [1,2,3,4,5,6,7]
p a.collect!{|x| x*10}
p a
p b.collect{|x| x*10}
p b
  
#分割
puts("----> 分割")
p "1,2,3,4,5".split(",")  
p "1\t2\t3\t4\t5".split("\t")
p "1+-+2+-+3+-+4+-+5".split("+-+")

#ハッシュ
puts("----> ハッシュ")
hash = Hash.new
hash["a"] = 1;
hash["b"] = 2;
hash["c"] = 3;
  
#値取得
puts(hash["a"]);

#キーチェック
puts (hash.has_key?("a"));

#削除
hash.delete("a");

#キーリスト
puts("キーリスト")
puts(hash.keys());

#値リスト
puts("値リスト")
puts(hash.values());

#キーと値リスト
puts("キーと値リスト")
hash.each{|key,value|
  puts("#{key} - #{value}")
}
   
#メソッド
puts("メソッド")

def t_func1(x)
  puts("<#{x}>")
end
p t_func1(2)

def t_func2(x, y)
  return x+y
end  

p t_func2(1,2).to_s

 


#------------------------------------------------------------------------------- 集合
puts("--------------------> 集合")
require 'set'
fruits1 = Set["apple", "banana", "lemon"]
p fruits1
    
#追加
fruits1.add("melon")
p fruits1

fruits2 = Set["suica", "banana", "mikan"]

#和集合
puts("和集合")  
p fruits1 | fruits2
  
#積集合
puts("積集合")  
p fruits1 & fruits2

#差集合
puts("差集合")  
p fruits1 - fruits2




#------------------------------------------------------------------------------- 出力
puts("--------------------> 出力")

#---- 出力フォーマット
puts("----> 出力フォーマット");
val1 = 1
str1= "baka"
puts "#{val1} - #{str1}"

#---- 出力フォーマット
printf("%8d\t%s",10,"aoi");
  
#---- パーセント記法
puts ("----> パーセント記法")
puts %q[あめんぼ["amenbo"]]




#------------------------------------------------------------------------------- 正規表現
puts("--------------------> 正規表現")
str="rubytest";
r= Regexp.new("^ruby");
if r =~ str
  puts("match");
elsif 
  puts("no match");
end

#マッチする複数のデータを取得
datas = "abc123abc456abc789".scan(/\d{3}/);
puts(datas);




#------------------------------------------------------------------------------- 例外
puts("--------------------> 例外")
begin
  # 実行する処理
  dest = open("backup/passwd", "w")
rescue
  # 例外が発生したときの処理
  puts("例外が発生したときの処理")
else
  # 例外が発生しなかったときに実行される処理
  puts("例外が発生しなかったときに実行される処理")
ensure
  # 例外の発生有無に関わらず最後に必ず実行する処理
  puts("例外の発生有無に関わらず最後に必ず実行する処理")
end




#------------------------------------------------------------------------------- sort
puts("--------------------> sort")

#単純なソート
puts("----> simple sort");
arr_datas = []
arr_datas.push("2")
arr_datas.push("1")
arr_datas.push("3")
p arr_datas.sort{|x,y| x.to_i <=> y.to_i}

#タブ区切りの値にてソート
puts("----> tab sort");
arr_datas=[]
arr_datas.push("a\t3");
arr_datas.push("c\t1");
arr_datas.push("d\t2");
arr_datas.push("b\t4");
puts(arr_datas.sort{|a,b| a.split("\t")[1] <=> b.split("\t")[1]});
  
#タブ区切りの値にてソート（リバース）
puts("----> reverse");  
puts(arr_datas.sort{|a,b| a.split("\t")[1] <=> b.split("\t")[1]}.reverse());

#ハッシュソート
puts("----> hash sort");
hash = {};
hash["a"] = 2;
hash["c"] = 1;
hash["b"] = 3;

#hash キーでソート
hash.sort{|a,b| a[0] <=>b [0]}.each{|a1,b1| puts("#{a1} - #{b1}")};
  
#hash  値でソート
hash.sort{|a,b| a[1] <=> b[1]}.each{|name,value| puts("#{name} - #{value}")};

    
  

#------------------------------------------------------------------------------- file
puts("--------------------> file")
require 'my_module'
include FileUtilty

#ファイルの読込書き込み
puts("----> ファイルの読込書き込み")
data_lines = []
data_lines = read_file("test_utf8.txt","r:UTF-8")
write_file("save_test.txt","w:UTF-8",data_lines)

#ディレクトリ内の指定拡張子ファイルリストを取得
puts("----> ディレクトリ内の指定拡張子ファイルリストを取得")
files = get_filenames(".\\", '.txt')

files.each do |f|
  puts(f)
end 


#------------------------------------------------------------------------------- class
puts("--------------------> class")
=begin

- file:hello_count.rb -
# -*- coding: utf-8 -*-

#------------------------------------------------ HelloCount class 
class HelloCount
  
  #定数
  VERSION = "1.00"
  
  #インスタンス変数
  @msg="";
  
  #クラス変数
  @@count=0
  
  
  attr_reader :msg
  #attr_writer :
  attr_accessor :count
  
  #コンストラクタ
  def initialize(msg)
    @msg = msg
  end

  
  #Hello
  def Hello()
    @@count += 1
    puts(@msg )
  end
end


#----- HelloCountKeisho class 
class HelloCountKeisho < HelloCount
  def Hello()
    puts "<"+ @msg + ">"
  end
end

=end


#クラス読込
require '.\hello_count'

#クラス定数の参照
p HelloCount::VERSION

#クラス使用
h = HelloCount.new("Hello sasaki")
h.Hello()

#クラス継承
hk = HelloCountKeisho.new("Hello sasaki")
hk.Hello()




#------------------------------------------------------------------------------- xml
puts("--------------------> xml")
=begin

- file:guitars.xml -
<guitars title="My Guitars">
   <make name="Fender">
      <model sn="123456789" year="2006" country="japan">
         <name>62 Reissue Stratocaster</name>
         <price>750.00</price>
         <color>Fiesta Red</color>
      </model>
      <model sn="112233445" year="2006" country="mexico">
         <name>60s Reverse Headstock Stratocaster</name>
         <price>699.00</price>
         <color>Olympic White</color>
      </model>
   </make>
   <make name="Squier">
      <model sn="445322344" year="2003" country="China">
         <name>Standard Stratocaster</name>
         <price>179.99</price>
         <color>Cherry Sunburst</color>
      </model>
   </make>
</guitars>

=end

require 'rexml/document'
include REXML

doc = Document.new File.new("guitars.xml")
print(doc)
puts("")
puts "-------------------------------------------"
doc.elements.each("guitars/make/model/color"){|element| puts element.text}
puts "-------------------------------------------"

#model
doc.elements.each("guitars/make") do |element|
  
  #タグ名、属性
  puts element.name  + ":"+ element.attributes["name"]
  
  #size  
  puts element.elements.size
  
  #データ
  element.elements.each("model") do |eleModel|
    puts "\t" +  eleModel.attributes["sn"]
    puts "\t" +  eleModel.attributes["year"]
    puts "\t" +  eleModel.attributes["country"]
    puts "\t" +  eleModel.elements["name"].text
    puts "\t" +  eleModel.elements["price"].text
    puts "\t" +  eleModel.elements["color"].text
    puts ""
  end
end




#----------------------------------------------------------------------------- my_module.rb
# -*- coding: utf-8 -*-

#-------------------------------------------------------------------------------
# module:FileUtilty
#-------------------------------------------------------------------------------
module FileUtilty

  require 'find'
  
  #
  #ファイルから内容を取得します
  #
  #（例）data_lines = read_file("test_utf8.txt","r:UTF-8");
  #
  def read_file(file_path, mode)
    data_lines=[]
      
    File.open(file_path, mode) do |f|
      while line = f.gets
        data_lines.push(line.chomp())
      end
    end  
  
    return data_lines
  end
  
  #
  #ファイルに保存します
  #
  #（例）write_file("save_test.txt","w:UTF-8",data_lines)
  #
  def write_file(file_path, mode, lines)
    File.open(file_path, mode) do |f|
      lines.each do |line| 
        f.puts line;
      end  
    end
  end
 
  
  #
  #指定ディレクトリのファイルを取得します
  #
  def get_filenames(dir, extname)
    files = []
    
    Find.find(dir) do |f|
      if File.file? f
        if File.extname(f) == extname
          files.push(f)
        end
      end
    end
    
    return files
  end
  
end


```

# sample-2

```ruby
#-------------------------------------------------------------------------------
# ruby - relearn
#-------------------------------------------------------------------------------
print("ruby−開始\n");

str = "abcdefg";
p str.upcase();
puts(str[0,2]);


str_char = "b";
if str_char == "b"
  puts("equal");
elsif str_char == "c"
  puts("equal");
else
  puts("not equal");
end

str_case = "a";
case str_case
  when "a"
    puts("equal a");
  when "b"
    puts("equal b");
end

for i in 5.times()
  puts(i);
end

w_count = 0;
while w_count < 5
  puts(w_count);
  w_count += 1;
end

puts("配列");
a_datas = [];
a_datas.push(1);
a_datas.push(2);
a_datas.push(3);

a_datas.each do |d|
  puts(d);
end

puts("abcdef".length());
puts(a_datas.join("-"));

a_datas.unshift(100);
a_datas.push(999);
puts(a_datas.join("-"));
a_datas.shift();
puts(a_datas.join("-"));


#関数
def test_func(aa)
  puts("->" + aa);
end

test_func("atack");

puts("------------------------------------------------------------ 関数");
# ===  テストメソッド
#   本メソッドは、テスト用の
#   メソッドである。
# ====  引数
#  bin_data:  チェックサム生成対象となるバイナリデータ
# ====  戻り値
#   生成されたチェックサムを文字列として戻す
def sakura1()
    puts("sakura1")
end

def sakura2
  puts("sakura2")
end

sakura1
sakura2



puts("------------------------------------------------------------ 配列");

fruits = ["apple", "orange", "banana"];

puts("---------- join");
puts(fruits.join("-"));

puts("---------- push/pop");
fruits.push("melon");
puts(fruits.join("-"));
puts(fruits.pop());
puts(fruits.join("-"));
puts(fruits.length);

puts("---------- unshift/shift");
fruits.shift();
puts(fruits.join("-"));
fruits.unshift("apple");
puts(fruits.join("-"));

puts("---------- 部分抽出");
puts(fruits[0,2]);

puts("---------- clear");
fruits.clear();
puts(fruits.join("-"))

puts("---------- 配列動詞の結合");
fruits = ["apple", "orange", "banana"];
fruits2 = ["mikan", "nashi"];
fruits.concat(fruits2);
puts(fruits.join("-"));

puts("---------- 複数の要素を同時に変更");
cs1 = "100";
cs2 = "200";
index1,index2 = 1,2;
fruits[index1, index2] = [cs1, cs2];
puts(fruits.join("-"));

puts("---------- simple sort");
num_array = [5,3,1,4,2];
puts(num_array.sort());

puts("---------- 条件 sort");
str_num_array = ["Hitoshi,045", "Sizuo,046", "Yoshi,0138"]
puts(str_num_array.sort{ |a,b| b.split(",")[1] <=> a.split(",")[1] });

puts("----------  reverse");
num_array = [1, 2, 3, 4, 5];
puts(num_array.reverse());

puts("----------  指定位置を削除");
puts(fruits.join("-"));
fruits.delete_at(3);
puts(fruits.join("-"));

puts("----------  一致する要素を削除");
puts(fruits.join("-"));
fruits.delete("nashi");
puts(fruits.join("-"));

puts("----------  配列をユニーク化");
num_array = [1,2,3,1,2,3,4];
puts(num_array.uniq());

puts("----------  配列から指定条件を満たす要素を取り除く(真になった要素を取り除いた要素を返す)");
num_array = [1,2,3,4,5];
puts(num_array.delete_if{|x| x < 3});

puts("---------- 指定条件を満たす要素を抽出する");
num_array = [1,2,3,4,5];
puts(num_array.select{|x| x < 3});

puts("---------- 配列の要素を探す");
num_array = [1,2,3,4,5];
puts(num_array.index(3));
puts(num_array.index(100));


puts("------------------------------------------------------------ ハッシュ");
puts("---------- ハッシュを定義、取得");
fruits_hash = {"apple" => 10, "orange" => 20, "banana" => 30};
puts(fruits_hash['apple']);
puts(fruits_hash.fetch('pear', 40));  #初期値を設定

puts("---------- ハッシュに要素を追加");
tmp_hash = Hash::new;
tmp_hash['first'] = 1;
puts(tmp_hash['first']);
tmp_hash.store('second',2);
puts(tmp_hash['second']);

puts("---------- ハッシュにキーが存在するかどうか");
puts(fruits_hash.has_key?("apple"));
puts(fruits_hash.has_key?("pear"));

puts("---------- ハッシュの要素数");
puts(fruits_hash.length);

puts("---------- キーが存在しない場合のデフォルトを設定");
fruits_hash.default = -99;
puts(fruits_hash['nashi']);

puts("---------- ハッシュからエントリーを削除");
fruits_hash.store("kaki", 99);
p (fruits_hash);
fruits_hash.delete("kaki")
p (fruits_hash);

puts("----- キーが存在しなければブロックを実行");
fruits_hash.delete("kaki") {|key| puts("#{key} not exists!")};

puts("----- ブロックを評価、真なら要素を削除");
p fruits_hash;
fruits_hash.delete_if{|key,value| value < 30};
p fruits_hash;

puts("---------- ハッシュの全エントリに対してブロックを実行");
fruits_hash = {"apple" => 10, "orange" => 20, "banana" => 30};
fruits_hash.each_key{|key| puts(fruits_hash[key]); }
fruits_hash.each_pair{|key, value| puts( "#{key}:#{value}") }

puts("---------- ハッシュのキー、値を配列へ変換");
p fruits_hash.keys
p fruits_hash.values

puts("---------- ハッシュのクリア");
fruits_hash = {}
p fruits_hash
fruits_hash = {"apple" => 10, "orange" => 20, "banana" => 30};
p fruits_hash
fruits_hash.clear
p fruits_hash

puts("---------- ハッシュのソート");
fruits_hash = {"apple" => 10, "orange" => 20, "banana" => 30};
fruits_hash.each { |key,value|
  puts("#{key}:#{value}")
}

puts("---------- ハッシュのキーによる昇順ソート");
fruits_hash.sort.each { |key, value|
  puts("#{key}:#{value}")
}

puts("---------- ハッシュのキーによる降順ソート");
fruits_hash.sort.reverse.each { |key, value|
  puts("#{key}:#{value}")
}

puts("---------- ハッシュの値による昇順ソート");
fruits_hash.sort{|a,b|
  a[1] <=> b[1]
}.each { |name, value|
  puts("#{name}:#{value}")
}

puts("---------- ハッシュの値による降順ソート");
fruits_hash.sort{|a,b|
  b[1] <=> a[1]
}.each { |name, value|
  puts("#{name}:#{value}")
}


puts("------------------------------------------------------------　文字列");

puts("---------- 文字列の結合");
str="abc"
puts(str)
str = str + "def"
puts(str)

puts("---------- upcase/downcase");
str="abcdefg"
puts(str);
puts(str.upcase);
puts(str.downcase);

puts("---------- コマンドの実行結果を文字列へ");
s = `ls -al`
puts(s)

puts("---------- 部分文字列を取り出す");
s = "abcdefg"
p s[0,2]
p s[3,3]
p s[-1,1]

puts("---------- 文字列中の式を評価して展開");
val = 123
puts("val:#{val}")

puts("---------- 先頭と末尾の空白を削除");
s = " a d c d "
p s
p s.strip

puts("---------- 文字列を整数に変換");
i = 1
s = "999";
i = i+ s.to_i;
p i

puts("---------- 文字列を少数に変換");
ff1 = "10.2"
ff2 = 0.8
ff2 += ff1.to_f
puts ff2

puts("---------- 文字列を置換");
s = " apple banana orange apple pear"
puts(s.sub("apple", "APPLE"))
puts(s.gsub("apple", "APPLE"))

puts("---------- 文字列に含まれてる任意の文字列の位置を求める");
s = "apple banana orange apple pear"
p s.index("banana")
p s.rindex("apple")

puts("---------- 区切り（split）");
s = "apple,banana,orange,apple,pear"
p s.split(',')

puts("---------- パターンマッチ");
s = "apple_1 orange_2 apple_3 pear_4"
p s.scan(/ (p.+_\d{1})/);


puts("------------------------------------------------------------　制御構造");
puts("---------- if")
a = 0
if a == 0
  puts("a equal 0");
elsif a == 1
  puts("a equal 1");
else
  puts("a no equal 0 or 1");
end

puts("---------- case")
score = 81
case score
  when 0..49
    puts("failure")
  when 50..79
    puts("pass")
  else
    puts("excellent")
end

puts("---------- while")
count = 0
while count < 3
  count += 1
  puts(count)
end

puts("---------- for .." )
for i in 0..5
  puts(i)
end

puts("---------- for times" )
for i in 3.times
  puts(i)
end

puts("---------- times")
5.times{|n|
  puts(n)
}


puts("------------------------------------------------------------　クラス");

class SampleClass

  #get/set
  attr_accessor :count;

  #get
  #attr_reader :


  #set
  #attr_writer

  def initialize(count)
    #クラス変数
    @@max_count = 100;

    #インスタンス変数
    @count = count
    @msg = "";

  end

  #-------------------- public
  public


  def get_count
    @count
  end

  def set_msg(msg = "default msg")
    @msg = msg
  end

  def get_msg()
    return "get_msg -> " + @msg
  end

  #-------------------- protected
  protected

  #-------------------- private
  private

  def get_msg_2()
    return "get_msg_2 -> "+ @msg + @msg
  end

end

c = SampleClass.new(999)
#p c.get_count
#p c.count

puts("---------- メソッドの仮引数でデフォルトを指定")
c.set_msg("hello test")
p c.get_msg
c.set_msg()
p c.get_msg


puts("---------- 可変引数")
def order (id, *list)
  puts("id:#{id}");
  list.each{|data|
    puts("#{data}")
  }
end

order("abc123", 100, 200, 300)

puts("---------- 引数にブロックを渡す")
def func_block(x, y, &block)
  return x + block.call(y, 2)
end

p func_block(1,2){|a,b| a * b}


puts("------------------------------------------------------------　ファイル");
puts("---------- テキストファイルをオープン、内容を出力、書き込み")
File::open("data.txt", "r:utf8"){|f|
  f.each{|line|
    puts(line)
  }
}

File::open("data.txt", "a:utf8"){|f|
  f.puts("add text");
}


puts("---------- ファイル名解析")
p File::dirname("/hoge/data.txt")
p File::basename("/hoge/data.txt", ".txt")
p File::extname("/hoge/data.txt")

puts("---------- ファイルパスの結合")
p File.join("data_dir_1","data_dir_2", "file.txt")


puts("---------- ファイル名の存在チェック")
p File.exist?("data.txt")


puts("------------------------------------------------------------　ディレクトリ");
#Dir::mkdir("dir_test")
#Dir::rmdir("dir_test")


puts("---------- ディレクトリのファイル名の配列を取得")
p Dir.glob("*.txt")


puts("------------------------------------------------------------　モジュール");
require "./lib/sample_module"
include SampleModule
SampleModule.hello()



puts("------------------------------------------------------------　例外");
begin
  #---------- 処理
  puts("job")
  r = 1 / 0
rescue => exec
  #---------- 例外発生時
  puts("rescue")
  puts(" -> error!" + exec)

else
  #---------- 例外未発生
  puts("else")

ensure
  #---------- 必須最終処理
  puts("ensure")
end


puts("------------------------------------------------------------
外部クラスファイル読み込み");
require("./lib/test_class")
tc = TestClass.new("suzki")
puts(tc.get_name())
puts(tc.get_name2())




puts("");
puts("------------------------------------------------------------");
puts("end / ruby "+ RUBY_VERSION)
puts("------------------------------------------------------------");
||<

**ruby db処理
>|ruby|
#-------------------------------------------------------------------------------
# mysql-test
#-------------------------------------------------------------------------------
require 'rubygems'
require 'mysql'

puts("========== mysql test start");
db = Mysql.connect("127.0.0.1", "root", "1234","db1")

# select-1 / each do
db.query("select bang, name, tosi from tb1").each do |bang, name, tosi|
    puts(bang + ":" + name + ":" +  tosi)
end

#select-2 / each
rows = db.query("select bang, name, tosi from tb1")
rows.each do |row|
    puts(row[0] + ":" + row[1] + ":" + row[2]);
end

#select-3 / each_hash
rows = db.query("select bang, name, tosi from tb1")
rows.each_hash do |row|
    puts("#{row['bang']} #{row['name']} #{row['tosi']}");
end

# count
res = db.query("select count(*) from tb1")
puts("data_count:" + res.fetch_row[0].to_s)


#insert / テーブル設定:InnoDB
db.query("START TRANSACTION")
db.query("insert into tb1 (bang,name,tosi) values('C101','mimura',31)");
#例外テスト
reigai_val = 1 / 0

rescue => exec
  puts("例外発生")
  puts("exception:" + exec)
  db.query("ROLLBACK")
else
  puts("正常終了")
  db.query("COMMIT")
ensure
  puts("最終処理")
  db.close if db
end

puts("========== mysql test end")
```