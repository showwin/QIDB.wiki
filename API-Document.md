URL: `/api/v1/definition_api?project=xxx&id=yyy`

**xxxの選択肢**
* qip: QIP
* jha: 日病
* jmha: 全自病協
* sai: 済生会
* min: 全日本民医連
* jma: 日本医師会
* ajha: 全日病
* nho: 国病
* rofuku: 労災
* jamcf: 慢医協

**yyyの選択肢**
* all: 全ての定義書
* 1234: 指標番号が1234の定義書

#### 使用例
* **/api/v1/definition_api?project=qip&id=1234**  
QIPの指標番号1234の定義書

* **/api/v1/definition_api?id=all**  
全ての機関のすべての定義書

* **/api/v1/definition_api?project=qip&id=all**  
QIPのすべての定義書

#### 各データの説明
|変数名|意味|型|詳細|
|:--|:--|:--|:--|
|projects|プロジェクト名と指標番号一覧|JSON|下のnameとnumberを複数持つ|
|name|プロジェクト名|文字列|[QIP, 日病, 全自病協, 済生会, 全日本民医連, 日本医師会, 全日病, 国病, 労災, 慢医協] のいずれか|
|number|指標番号|文字列||
|years|年度|文字列|2008から2014の偶数年が複数個|
|group|指標群|文字列|例: 脳卒中|
|name|名称|文字列||
|meaning|意義|文字列||
|dataset|必要なデータセット|文字列の配列|[DPC様式1, Fファイル, EFファイル, Dファイル, その他(自由記述)]から複数個|
|def_summary|定義の要約|JSON|{def_numer, def_denom}を子にもつ| 
|def_summary_denom|分母の定義の要約|文字列|| 
|def_summary_numer|分子の定義の要約|文字列||
|definitions|指標の定義/算出方法|JSON||
|def_numer|分子の定義|JSON|例:{explanation=>"レセ電コードになんとか", data=>[{"薬価基準コード7桁"=>["3399007", "3399100", "3999411", "2190408"]} を子に複数持つ|
|def_demon|分母の定義||JSON同上|
|drag_output|薬剤一覧の出力|真偽値|true または false|
|factor_definition|リスクの調整因子の定義|真偽値|true または false| 
|factor_definition_detail|定義の詳細|文字列|
|method|指標の算出方法|JSON|{method_explanation, method_unit} を子に持つ
|method_explanation|算出方法の説明|文字列||
|method_unit|単位|文字列||
|order|結果提示時の並び順|文字列|'asc' または 'desc'
|notice|測定上の限界/解釈上の注意|文字列||
|standard_value|参考値|文字列||
|references|参考資料|文字列の配列|| 
|review_span|定義見直しのタイミング|文字列||
|indicator|指標タイプ|文字列|[割合, リスク調整, 平均値, 中央値]のいずれか|
|created_at|作成日|文字列||
|change_logs|変更履歴|JSON|{editor, message}を複数子に持つ|
|editor|変更者|文字列||
|message|変更時のメッセージ|文字列||
