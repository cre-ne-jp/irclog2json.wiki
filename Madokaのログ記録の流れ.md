`plugin/server/種類.mpi` に処理が書かれており、メッセージの種類に合わせた処理が実行される。その際に以下を呼ぶ。

```perl
&mes(メッセージ, $chanr);
``` 

# `mes` 関数

`madoka.pl` の662行。

```perl
sub mes {
  # 引数
  my($mes, $chan) = @_;

  # 改行コードを消す
  $mes =~ s/\r*\n$//;

  # メッセージをキャッシュに残す
  if ($yr_cache && $chan ne 'D') {
    push(@cache_mes, $mes);
    shift(@cache_mes) if $#cache_mes > $yr_cache;
  }

  # ログ記録対象チャンネルならばログに残す
  &Log("$mes\n", $chan || 'ALL') if &list_exist($plugin_list, 'log');
}
```