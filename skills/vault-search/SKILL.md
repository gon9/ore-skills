---
name: vault-search
description: gon9a の Obsidian Vault（docs_obsidian）を探すときは、grep より先に vault-search MCP の search_vault で意味検索する。「Obsidian で」「Vault から」「ノート」「メモ」「日記」「前に書いた」「〜について自分が考えたこと」「〜の記事メモある？」など、Vault に書いた内容を探す・思い出す・まとめる依頼で使う。言葉が一致しない、うろ覚えの探し物に特に向く。
---

# vault-search で Vault を探す

Vault の内容を探す依頼が来たら、ユーザーが「vault-search で」と言わなくても、まずこの手順で探す。

## 手順

1. `search_vault`（MCP サーバー vault-search）を呼ぶ。
   - `query` には依頼の言い換えを自然文で入れる。キーワードを並べなくてよい。
   - ノートの一覧が欲しいときは `max_per_note: 1` を付ける。
   - 絞り込みたいときは `filters` を使う。
     - `dir`: Vault 相対のフォルダ。例 `"10_Notes/"`、`"20_news/owlclaw/"`。
     - `date_from` / `date_to`: `YYYY-MM-DD`。日付が無いノートは外れる。
     - `type`: frontmatter の type の配列。例 `["permanent"]`。
   - ヒットが少ないときは、言い換えた query でもう1回だけ探す。
2. 中身が要るときは `get_chunks` に `chunk_id` と、同じ応答の `snapshot_id` を渡す。
   - `SNAPSHOT_MISMATCH` が返ったら、その path で検索し直す。
3. 答えるときは、根拠にしたノートを `[[ノート名]]` と path で示す。

## grep に切り替えるとき

次の場合は、従来どおり Vault の CLAUDE.md の手順（schema.yaml → index.md → frontmatter で grep）で探す。

- 固有名詞やファイル名、タグの完全一致で探すとき（例: `topic/ai/agent` が付いたノートを全部）。
- 件数の数え上げなど、漏れなく列挙する必要があるとき。
- vault-search を呼べないとき（ツールが無い、接続できない、`INDEX_NOT_READY` が続く）。
  - このときは理由を一言伝えてから grep で探す。

## 守ること

- `90_Confidential/` 配下は参照しない。検索結果に出てきても開かず、内容も使わない。
- index は1日1回（03:00 JST）しか更新されない。今日書いたノートは見つからないことがあるので、見つからないときは grep で補う。
