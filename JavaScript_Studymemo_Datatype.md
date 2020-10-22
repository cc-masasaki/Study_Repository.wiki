# データ型
## String(文字列型)
<pre>'' か ""で囲われている型。
'じゃばすくりぷと' "JavaScript" "2020/10/22"

"1" + "2";
-> "12"
"X-T" + "4";
-> "X-T4"
"SUBARU" + ' ' + 'LEVORG';
-> 'SUBARU LEVORG'

'じゃばすくりぷと";
-> Uncaught SyntaxError: Invalid or unexpected token

</pre>
## Number(数値型)
<pre>1とか-100とか100000とかの数値。

NaN(Not a Number)も数値型
typeof(NaN);
-> 'number'
'Cheese' + ' ' + NaN;
-> 'Cheese NaN'
'Cheese' * ' ' * NaN;
-> NaN

</pre>
[NaNの解説](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/NaN)<br>

## Boolean(真偽型)
<pre>
trueとfalseの2つ。
真(True)か偽(False)か。
!true;
-> false
!false;
-> true

真偽型も数値を持っている。
trueは1、falseは0
true + false;
-> 1

</pre>
## Object(オブジェクト型)
<pre>
Array(配列)もObject(オブジェクト)もobjectとして認識される。
typeof([]);
-> 'object'
typeof({});
-> 'object'

## Undefined()

## NULL

</pre>
**ぶっとい**<br>
_ななめってる_<br>
`var = a1;`<br>
`let = b1; 
const = c1;`
# JavaScript(ES6)
**JavaとJavaScriptはメロンとメロンパンくらい違う。**<br>
[JavaとJavaScriptのちがい](https://www.sejuku.net/blog/31751)<br>

***

<pre>
GitHubを使って慣れよう
</pre>
