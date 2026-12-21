---
title: "kai_ch_chen 的 AI 工作流案例：今天opus 4.8推出新功能 Claude Code Workflow 但你的跟我"
source_url: "https://www.threads.com/@kai_ch_chen/post/DY7E3oSmqtm"
source_author: "kai_ch_chen"
post_id: "DY7E3oSmqtm"
language: "unknown"
category: "coding"
tools:
  - "Claude"
  - "Claude Code"
status: "draft"
content_quality: "strong"
zh_ratio: 0.0183
generated_at: "2026-12-21T06:04:30+00:00"
---

# kai_ch_chen 的 AI 工作流案例：今天opus 4.8推出新功能 Claude Code Workflow 但你的跟我

> 狀態：自動草稿。本文由公開 Threads 抓取結果產生，尚未人工校稿。

## 一句話結論

今天opus 4.8推出新功能 Claude Code Workflow 但你的跟我的一樣嗎？

## 這篇在解決什麼問題

這篇來源指向一個 AI 應用或工作流案例。根據目前抓到的公開文字，核心價值在於把工具、步驟或方法整理成可重複使用的做法。

## 使用工具

Claude、Claude Code

## 原始工作流拆解

1. 乍看大家都有超棒團隊可以用，但實際上⋯ 它是已存的 subagent / skill 上編排；所以當你的基本功夫越好，workflow的效果也越好￼
2. 底層機制（Anthropic 官方）： • Workflow = Claude 即時寫的 JS 腳本 • 同一句「audit API」,根據你的 codebase 寫出不同編排 • subagent 一律 acceptEdits + 繼承 allowlist • 同時 16 隻 / 單次 1000 隻上限

## 可以直接複製的做法

1. 先確認你的輸入資料是什麼，例如文件、貼文、客戶資料、程式碼或任務描述。
2. 將原文中的 AI 工具與步驟拆成固定 SOP。
3. 用小範圍案例測試一次，不要一開始就全自動化。
4. 把輸出結果保存到 Sheet、Notion、GitHub 或你的知識庫。
5. 成功後再擴大成可重複執行的工作流。

## 適合誰使用

- 想收集繁中 AI 實戰案例的人
- 想把 Threads 靈感轉成內部 SOP 的營運或 PM
- 想建立 AI 工作流知識庫的團隊

## 限制與風險

- 這是自動草稿，只能根據公開抓到的文字整理。
- 如果原文需要登入、圖片 OCR 或完整留言串，內容可能不完整。
- 回覆區只整理公開抓得到的候選文字，不代表完整留言脈絡。

## 回覆區重點

reply_summary_status: `partial`

- Title: Kai Chen (@kai_ch_chen) on Threads

URL Source: http://www.threads.com/@kai_ch_chen/post/DY7E3oSmqtm

Final URL: https://www.threads.com/@kai_ch_chen/post/DY7E3oSmqtm

Markdown Content:
[](https://www.threads.com/)

[Home](https://www.threads.com/)

New
- pstack 想解決的就是這件事。它原本是 Lauren Tan（網路暱稱 poteto）發布在 Cursor 官方外掛庫（cursor/plugins）裡的一套「有主見的 Agent 技能堆疊」（opinionated skill stack）。Michael Denyer 把它移植成 pstack-claude，讓 Claude Code、Codex、Pi、GitHub Copilot，以及 opencode、Gemini CLI 這類支援 Agent Skills 的工具都能使用。
- [![Image 9: Orchestrate subagents at scale with dynamic workflows - Claude Code Docs](https://external-atl3-2.xx.fbcdn.net/emg1/v/t13/11422783865225561921?url=https%3A%2F%2Fclaude-code.mintlify.app%2F_mintlify%2Fapi%2Fog%2Fv2%3Fdivision%3DAgents%2Band%2Bparall
- ① Mosh 的立場：這是軟體工程課不是 vibe coding，AI 產生的每一行都要審、要重構；就像電鋸沒有取代木工，寫程式只是工程的一部分。 ② 上手設定：在 VS Code 終端機跑、/terminal-setup 啟用 Shift+Enter 換行、! 執行 shell、@ 引用檔案；權限選本次允許所有編輯，再用原始碼控制面板逐檔審。 ③ /init 建立 [CLAUDE.md](https://l.threads.com/?u=http%3A%2F%2FCLAUDE.md%2F&e=AUBhWnOwLW
- 完整整理在 FB：安格列 [github.com/shanr…](https://l.threads.com/?u=http%3A%2F%2Fgithub.com%2Fshanraisshan%2Fclaude-code-best-practice&e=AUBhWnOwLWAGyynAVNYpeAyftNIRAgDkwMUe0f30koEfT1ZvdSRNe8kjMOGqL6equuPzDFtrWvfoNcXTFLBay2EuTSrDYsSCi1QKQMXpWAQdahpJ7Wl6ebHPQLaYmFFxVdw)

## 抓取品質

- content_quality: `strong`
- keyword_hits: AI、Claude、Agent、agent、workflow
- zh_ratio: `0.0183`
- source_url: https://www.threads.com/@kai_ch_chen/post/DY7E3oSmqtm

## 原始抓取內容

```text
Title: Kai Chen (@kai_ch_chen) on Threads

URL Source: https://www.threads.com/@kai_ch_chen/post/DY7E3oSmqtm

Markdown Content:
[](https://www.threads.com/)

[Home](https://www.threads.com/)

New thread

[Search](https://www.threads.com/search)

Messages

Activity

Profile

Insights

[Log in](https://www.threads.com/login?show_choice_screen=false)

More

[](https://www.threads.com/)

[](https://www.threads.com/)

[](https://www.threads.com/search)

# [Thread](https://www.threads.com/@kai_ch_chen/post/DY7E3oSmqtm)

1.9K views

[![Image 2: kai_ch_chen’s profile picture](https://scontent-atl3-2.cdninstagram.com/v/t51.82787-19/842421879_17989821741115625_4127758461532433539_n.jpg?stp=dst-jpg_s150x150_tt6&_nc_cat=101&_nc_map=urlgen_bucketless&ig_cache_key=GHdWNjLpqHPGpek-AIPsQHJzvkg5bmNDAQAB1501500j-ccb7-5&ccb=7-5&_nc_sid=43db74&efg=eyJ2ZW5jb2RlX3RhZyI6InByb2ZpbGVfcGljLnd3dy4xNTAuQzMifQ%3D%3D&_nc_ohc=O5Ng8c8flsgQ7kNvwER8ntN&_nc_oc=AdqeK3ucn3xFcDZoHR-wBdtwnp9LKA8GXT4SQX_8n75Qcp9gOWk4MJExP6pUfZGv678hi7SDGkGXYypJ_IzVE96X&_nc_zt=24&_nc_ht=scontent-atl3-2.cdninstagram.com&_nc_gid=pn79KyZg4GZSG3EV3C7tag&_nc_ss=7b389&_nc_ct=FQQlChUKLDwVAhUCAAAA&oh=00_AQWXJcpmX0hyTOb4pXunQQbvbWnpaQtQcYMZ8u-5YyAXeQ&oe=6B2EA3B6)](https://www.threads.com/@kai_ch_chen)

[kai_ch_chen](https://www.threads.com/@kai_ch_chen)

[05/29/26](https://www.threads.com/@kai_ch_chen/post/DY7E3oSmqtm)

今天opus 4.8推出新功能 Claude Code Workflow 但你的跟我的一樣嗎？

乍看大家都有超棒團隊可以用，但實際上⋯ 它是已存的 subagent / skill 上編排；所以當你的基本功夫越好，workflow的效果也越好￼

底層機制（Anthropic 官方）： • Workflow = Claude 即時寫的 JS 腳本 • 同一句「audit API」,根據你的 codebase 寫出不同編排 • subagent 一律 acceptEdits + 繼承 allowlist • 同時 16 隻 / 單次 1000 隻上限

3 件你能做: 1️⃣ /workflows 按 s 存成 /<name> 重跑 2️⃣ 路徑 .claude/workflows/ 或 ~/ 3️⃣ 弱 stage 換小 model 控成本

#ClaudeCode #AIWorkflow #VibeCoding

Translate

![Image 3](https://scontent-atl3-2.cdninstagram.com/v/t51.82787-15/708436994_17967927015115625_4354799560386143001_n.jpg?stp=dst-jpg_e35_tt6&_nc_cat=106&_nc_map=urlgen_bucketless&ig_cache_key=MzkwNzczNzUwOTI3MDkwNTUzOA%3D%3D.3-ccb7-5&ccb=7-5&_nc_sid=58cdad&efg=eyJ2ZW5jb2RlX3RhZyI6IkNBUk9VU0VMX0lURU0ueHBpZHIuMTA4MC5zZHIucmVndWxhcl9waG90by5DMy4hQWJDUXQ3a0hWZ0cifQ%3D%3D&_nc_ohc=sHtOY3qa3K0Q7kNvwFSHuzO&_nc_oc=AdqYecNF4TpPXbI1s_KTFldztXaBgMiwvmXkQtceLXIunlPWazYbvoanukUBR7kdcn-ST-mp3uEKATcdxvMNctw8&_nc_zt=23&_nc_ht=scontent-atl3-2.cdninstagram.com&_nc_gid=pn79KyZg4GZSG3EV3C7tag&_nc_ss=7b389&_nc_ct=FQQlFBUKLDwVCBUCJQQAAAA&oh=00_AQVKX5yu_yCF911peVWCr2LkdFI6Zhi-Jx-lFrcIpduf-w&oe=6B2EA7DC)

![Image 4](https://scontent-atl3-1.cdninstagram.com/v/t51.82787-15/710423704_17967927042115625_806239602093737943_n.jpg?stp=dst-jpg_e35_tt6&_nc_cat=111&_nc_map=urlgen_bucketless&ig_cache_key=MzkwNzczNzUwOTkyNTYwOTk1OA%3D%3D.3-ccb7-5&ccb=7-5&_nc_sid=58cdad&efg=eyJ2ZW5jb2RlX3RhZyI6IkNBUk9VU0VMX0lURU0ueHBpZHIuMTA4MC5zZHIucmVndWxhcl9waG90by5DMy4hQWJDUXQ3a0hWZ0cifQ%3D%3D&_nc_ohc=WZC5r85_TG8Q7kNvwErOSJE&_nc_oc=AdqJb_4iaESUc2jBVfCbLEnOl_zkXGw-JUGhNkjyUWkqtrbixR7vusPfjz3taIZqS1oq3cgn-AJQ_EkDHeX903or&_nc_zt=23&
```
