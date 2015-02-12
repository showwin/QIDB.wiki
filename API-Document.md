|変数名|意味|詳細|
|:--|:--|:--|
|project|プロジェクト名|[QIP,済生会,日本医師会,全国自治体病院] のいずれか|
|years|年度|2008から2014の偶数年が複数個|
|number|指標番号|例: 0426|
|group|指標群|例: 脳卒中|
|name|名称||
|meaning|意義||
|dataset|必要なデータセット|[DPC様式1, Fファイル, EFファイル, Dファイル, その他(自由記述)]から複数個|
|def_summary|定義の要約|{def_numer, def_denom}を子にもつ| 
|def_summary_numer|分子の定義の要約||
|def_summary_denom|分母の定義の要約|| 
|definitions|指標の定義/算出方法|
|def_numer|分子の定義|例:{explanation=>"レセ電コードになんとか", data=>[{"薬価基準コード7桁"=>["3399007", "3399100", "3999411", "2190408"]} を子に複数持つ|
|def_demon|分母の定義|同上|
|drag_output|薬剤一覧の出力|true または false|
|factor_definition|リスクの調整因子の定義|true または false| 
|factor_definition_detail|定義の詳細||
|method|指標の算出方法|{method_explanation, method_unit} を子に持つ
|method_explanation|算出方法の説明||
|method_unit|単位||
|order|結果提示時の並び順|'asc' または 'desc'
|notice|測定上の限界/解釈上の注意||
|standard_value|参考値||
|references|参考資料|| 
|review_span|定義見直しのタイミング||
|indicator|指標タイプ|[割合, リスク調整, 平均値, 中央値]のいずれか|
|created_at|作成日||
|change_logs|変更履歴|[editor, message]を複数子に持つ|
|editor|変更者||
|message|変更時のメッセージ||
