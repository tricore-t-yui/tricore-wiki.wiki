# 検証対象のLLM
- GPT4All ( OpenAI)
- LLaMA (Meta)
- Gemma (Google)

※他に検証必要そうなモデルがあれば追加する

# 動作要件
## GPT4All
- 対応OSはWindows、Mac、Linux
- 言語モデルに関わらず、CPUがAVX2に対応している必要がある
  - 確認方法：[[Windows](https://phst.hateblo.jp/entry/2020/10/10/000000)] [[Mac](https://qiita.com/STDNUL/items/e1521852a8c7f9044827)] [[Linux](https://zenn.dev/evakichi/articles/11bc5d571aa810)]
  - ちなみに社内サーバーは非対応
- 言語モデルにもよるが、マシンのメモリは最低8Gはあれば問題なさそう。16G推奨のものもある。

## LLaMA
- 対応OSはLinuxだけっぽい
- 特筆する条件はなく、家庭用のGPUとCPUで動作する模様
- 小規模モデルであればCPUだけでも動作する

## Gemma
- 対応OSはWindows、Mac、Linux
- 小規模モデルだとCPU単体でメモリ8Gで動作する模様（[目安](https://zenn.dev/cloud_ace/articles/gemma3-ollama-openwebui-rag#%E5%BF%85%E8%A6%81%E3%83%AA%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E7%9B%AE%E5%AE%89)）
   -  大規模モデルだと「RTX 4090（24GB）」と「メモリ32GB 以上」

# 特徴
## GPT4All
- インストーラーが用意されてるので導入が楽
- GUIが用意されてるので簡単に試せる
- 様々な言語モデルをダウンロードできるので、マシンの性能やその他状況に柔軟に対応できそう
  - 日本語対応のものもちらほら
  - LLamaやDeepSheek等の他社の言語モデルもある
  - <span style="color: red; ">商用可と商用不可の言語モデルがあるので要確認</span>

## LLaMA🦙
- バージョンが「LLaMA」「LLaMA2」「LLaMA3」の３つある
  - <span style="color: red; ">商用利用できるのは2と3のみ</span>
  - ひとつのバージョンにも複数のモデルが存在する
- 基本英語のLLMだが、一部日本語特化に改良されたモデルも存在する
  - [「GPT-4」を上回る日本語性能のLLM「Llama-3-ELYZA-JP」を開発しました](https://note.com/elyza/n/n360b6084fdbd)

## Gemma
- <span style="color: red; ">商用利用OK</span>
- 小規模モデルの1Bは英語のみだが、それより上の4B移行であれば140以上の言語に対応。日本語もいける。

# 導入
## GPT4All
- [無料のローカルLLMで自分だけのAIが作れるデスクトップ用GPT4Allの設定方法](https://note.com/masayuki_abe/n/n30ab8f4a79cd)
- [GPT4All ～みんなのGPTを試してみた～](https://qiita.com/riversun/items/fa98616cdd6288c12c31)

## LLaMA
- [OSS LLM をローカルでいろいろ動かしてみる](https://qiita.com/coitate/items/d9035acd3cfcdae96e8b)
- [Llama3.2 をローカルで動かしてみる](https://qiita.com/coitate/items/0ab96c3f092e4f8b1fa0)

## Gemma
- [Gemma 3 で RAG 機能付きの安全なローカル AI チャット環境を構築する](https://zenn.dev/cloud_ace/articles/gemma3-ollama-openwebui-rag#6.-%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97%E6%89%8B%E9%A0%86)

# その他参考
- [GPT4All FAQ](https://docs.gpt4all.io/old/gpt4all_faq.html#does-that-mean-gpt4all-is-compatible-with-all-llamacpp-models-and-vice-versa)
- [GPT-3.5世代のオープンな言語モデルを調べてみた](https://qiita.com/suzuki_sh/items/4193ec903c3bc3859c76)