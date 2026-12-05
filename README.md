# Little Reveal for Muse

赤ちゃんの性別をケーキ・風船・ギフトで発表するWebアプリ「Little Reveal」を、Museで再現するための設計書です。

## 使い方

以下の2行を、お手持ちのMuseに送ってください。

> https://github.com/mmasd-pq/little-reveal-muse
>
> このリポジトリの INSTALL_FOR_MUSE.md を読んで、私の環境に Little Reveal を構築して。公開版で、家族向けの共有URLをログインなしで開けるところまで確認して。

[設計書](INSTALL_FOR_MUSE.md)には、画面遷移、演出、共有URL、公開後のテストをまとめています。Museの静的ページ公開を使う設計で、外部のデータベースやサービスへの登録は不要です。性別は通常の画面では発表まで伏せられますが、URLのデータを解析すれば読み取れます。この設計書を使ったMuseでの再構築と公開は未検証です。

[元のLittle Revealを開く](https://little-reveal-mu.vercel.app/)
