# Motion Comic Studio — Gemini Skill

[English](#english) | [日本語](#日本語)

A Gemini Skill that transforms manga/comic PDFs or page images into a self-contained, single-file HTML **Motion Comic Studio**—complete with custom Lyria instrumental BGM, pre-embedded anime-style AI voices, outer-only neon speech-bubble highlights, panel-safe camera zoom, manual 8-handle adjustment, and synchronized video recording.

漫画PDFやページ画像から、Lyria専用BGM・アニメ声優風AI音声・外側ネオン吹き出し演出・コマ全体フィットズーム・手動枠調整・完全同期動画録画までブラウザだけで完結する **単一HTMLモーションコミック・スタジオ** を生成する Gemini スキルです。

---

## English

> **Requirements:** Built for Gemini Skills (beta). It relies on Gemini's `music_gen`, `text_to_speech`, `image_gen`, and Canvas. Other agents, such as Claude Code or Cursor, need equivalent tools swapped in. **Run it in Gemini's task mode.** Tested with Japanese comics only; `SKILL.en.md` and English comics are not yet tested.

### Key Features

- **Language & Reading Order Aware:** Detects the comic's language for voices, matches the studio UI to your language, and supports right-to-left, left-to-right, and vertical-scroll comics.
- **Hybrid PDF Handling:** Light PDFs are parsed and embedded automatically (zero re-uploads); large PDFs launch a Canvas drop-to-launch studio powered by PDF.js.
- **Custom Lyria Instrumental BGM:** Auto-generated instrumental BGM with balanced volume (50% base / 55% auto-ducking), pre-start intro (2.5s), and post-end fade-out tail (3.0s).
- **Pre-Embedded AI Voices (No API Key Needed):** Character and narrator TTS voices are compressed to 48kbps mono MP3 and embedded as a speaker-keyed map (`EMBEDDED_VOICES[itemId][speaker]`), keeping voice consistency even when swapping main characters.
- **Outer-Only Neon Highlights:** Multi-layer translucent neon strokes clipped strictly *outside* speech bubbles (`evenodd`) so text stays crisp and recording-safe.
- **Panel-Safe Camera Framing:** Zooms to the enclosing panel (`panel_box_2d`) rather than the bubble center, preventing cropped faces or artwork.
- **Interactive Editing & Synced Recording:** Drag-and-resize 8-handle bubble editor, sticky top playback controls, and `MediaRecorder` video export with a centered download modal.

### Included Files

| File | Description |
| :--- | :--- |
| `SKILL.md` | Gemini Skill definition (Japanese — original full version) |
| `SKILL.en.md` | Gemini Skill definition (English version) |
| `README.md` | Bilingual documentation (English / Japanese) |
| `LICENSE` | MIT License |

### How to Install / Use

1. **Import into Gemini Skills:**
   - Open your Gemini Skills settings and import `SKILL.md` (for Japanese) or `SKILL.en.md` (for English). Import only one: both use the same skill name.
2. **Invoke in Chat:** Switch Gemini to task mode first.
   - Attach a manga/comic PDF or page images and run:
     ```text
     @motion-comic-studio Turn this manga PDF into a motion comic studio with voice acting and BGM.
     ```

---

## 日本語

> **対応環境**: Gemini スキル向けのベータ版です。`music_gen` / `text_to_speech` / `image_gen` と Canvas を前提としています。Claude Code や Cursor などで使う場合は、同等のツールへの読み替えが必要です。**Geminiのタスクモードで使ってください。** 動作確認は日本語の漫画のみで、英語版（`SKILL.en.md`）と英語の漫画は未検証です。

### 主な機能

- **言語・読み順の自動判定**: 漫画の言語に合わせて音声を選び、画面は依頼した言語で表示します。右→左、左→右、縦スクロールに対応します。
- **ハイブリッドPDF対応**: 軽いPDFは全ページ解析・画像＆音声埋め込みまで全自動。大容量PDFも再アップロード不要で、その場に「PDFドロップ即スタジオ起動」のCanvas完結型スタジオを立ち上げます。
- **Lyria専用インストBGM**: 作品に合ったインストゥルメンタルBGMを生成し、最適音量（初期50%・自動ダッキング55%）・開始前イントロ（2.5秒）・終了後フェードアウト余韻（3.0秒）付きで組み込みます。
- **アニメ声優風AI音声の事前埋め込み（APIキー不要）**: 全キャラ＆ナレーターのTTSを48kbps mono MP3で内蔵。話者別マップ構造（`EMBEDDED_VOICES[itemId][speaker]`）により、主要キャラ間の話者切替時も他シーンと同一のAI声優ボイスを維持します。
- **枠内クリアな外側ネオン輪郭演出**: `evenodd` クリップ＋多層半透明ストロークにより、文字を邪魔せず録画時も消えないネオン発光を実現します。
- **コマ全体が欠けないカメラフレーミング**: 吹き出し単体ではなく所属コマ全体（`panel_box_2d`）にフィットするよう安全倍率でズーム・パンします。
- **手動微調整＆完全同期録画**: 8方向リサイズハンドルによる枠調整、上部固定の通し再生バー、録画完了時の中央ダウンロードポップアップを備えています。

### 同梱ファイル

| ファイル | 説明 |
| :--- | :--- |
| `SKILL.md` | Gemini スキル本体（日本語・オリジナル版） |
| `SKILL.en.md` | Gemini スキル本体（英語版） |
| `README.md` | 日英バイリンガル説明書 |
| `LICENSE` | MIT ライセンス |

### 導入・使い方

1. **Gemini スキルへインポート**
   - Gemini のスキル設定画面から `SKILL.md`（日本語版）または `SKILL.en.md`（英語版）を読み込みます。スキル名が同じなので、どちらか一方だけにしてください。
2. **チャットで呼び出し**（先にGeminiをタスクモードに切り替えます）
   - 漫画PDFまたはページ画像を添付して、以下のように指示します：
     ```text
     @motion-comic-studio この漫画PDFをモーションコミックスタジオにして動画化したい
     ```

---

## License

MIT License — see [LICENSE](./LICENSE) for details.
