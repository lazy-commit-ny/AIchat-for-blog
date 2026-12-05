# AIchat-for-blog
# Custom Browser LLM

[日本語](#日本語-japanese) | [English](#english)

---

## 日本語 (Japanese)

### 概要
**Custom Browser LLM** は、ブラウザ上で直接動作するクライアントサイド対話AIチャットインターフェースです。  
外部サーバーのチャットAPIに頼らず、WebGPU / WebAssembly ベースの軽量モデルとカスタムシステムプロンプト・知識注入機能によって、端末のブラウザ内で推論・応答生成を行います。

### 主な特徴
* **完全クライアントサイド推論:** ブラウザ上で軽量モデルを読み込み、ストリーミング形式でリアルタイムに応答を生成します。
* **思考プロセスの可視化:** 「クエリを分析しています」「〇〇について調べています」「回答をまとめています」といった処理ステップをチャット画面内に表示します。
* **柔軟なカスタマイズ:** 画面上の「設定」パネルから、モデルの種類・システムプロンプト（AIの性格や口調・ルール）・参照知識を自由に調整・保存できます。
* **レスポンシブ＆埋め込み対応:** 単体のWebアプリとしてはもちろん、ブログやWebサイトの右下フローティングチャット枠（`iframe`）にも組み込みやすいUI設計です。

### 使い方
1. **チャットを開始する:**  
   画面下部の入力欄に質問やメッセージを入力して「送信」ボタンを押すか、上部の「読込」ボタンを押すと推論モデルの準備が始まります。
   ※初回アクセス時はモデルデータのダウンロードに少し時間がかかります（2回目以降はブラウザのキャッシュにより高速に起動します）。
2. **思考ステップと応答の確認:**  
   送信後、クエリ分析や調査のステータス表示を経て、AIの回答がリアルタイムに生成されます。
3. **AIの性格・知識をカスタマイズする:**  
   画面右上の「設定」ボタンを押すと設定パネルが開きます。
   * **モデル選択:** 端末のスペックに合わせて軽量モデル（`Qwen2.5-0.5B` 等）を切り替えられます。
   * **システムプロンプト:** AIのキャラクター、口調、応答のルールを指定できます。
   * **追加の知識・メモ:** AIに参照させたい前提知識やメモを自由に書き込めます。
   * 編集後、「反映して保存」を押すとブラウザ（`localStorage`）に保存され、次の会話から適用されます。
4. **会話履歴のリセット:**  
   設定パネル内の「履歴クリア」を押すと、画面上のログと会話コンテキストをリセットできます。

### 推奨動作環境
* **対応ブラウザ:** WebGPU または WebAssembly に対応した最新版の Chrome、Edge、Safari 等（HTTPS環境でのアクセスが必要です）。
* **端末スペック:** ブラウザ上でモデルを展開するため、空きメモリに余裕のある PC・iPad・スマートフォンでの利用を推奨します。

### 開発状況・AI利用表記
* **開発段階について:**  
  本プロジェクトは現在**開発段階（テスト・ベータ版）**であり、未完成の機能、不具合、または不安定な挙動が含まれる場合があります。仕様・デザイン・使用モデルは予告なく変更、中断、または終了することがあります。
* **AIの利用について:**  
  ※本プログラムおよび関連コンテンツの一部にAIを使っています。

### 免責事項
1. **回答の正確性・無保証:** 生成AIの性質上、出力される回答には事実と異なる情報（ハルシネーション）、古い情報、不正確な表現、または不適切な内容が含まれる場合があります。著作権者および運営者は、回答の正確性、完全性、最新性、有用性、および特定目的への適合性について一切保証しません。
2. **専門的助言の否定（自己責任の原則）:** 本ソフトウェアが生成する情報は一般的な参考情報であり、医療、法律、税務、投資その他の専門的助言を構成するものではありません。AIの回答に基づく判断・行動はすべて利用者自身の責任において行うものとします。
3. **損害および端末負荷の免責:** 本ソフトウェアの利用、利用不能、動作不良、ブラウザや端末のメモリ消費・高負荷・発熱、外部モデルデータのダウンロードに伴う通信料の発生、またはデータの消失等によって利用者に生じた直接的・間接的・付随的・特別・結果的損害について、著作権者および運営者は一切の責任を負いません。
4. **サービスの変更・中断・終了:** 著作権者および運営者は、利用者への事前の通知なく、本ソフトウェアの内容、仕様、または公開をいつでも変更、中断、または終了できるものとし、これによって生じた損害について一切の責任を負いません。
5. **第三者との紛争:** 本ソフトウェアの利用に関連して利用者と第三者との間で生じた紛争について、著作権者および運営者は一切関与せず、責任を負いません。
6. **準拠法:** 本規約および免責事項の解釈・適用は、日本法に準拠するものとします。

### ライセンス
本ソフトウェアのソースコード、UIデザイン、独自プロンプトおよび関連資産の利用には、リポジトリ内の [`LICENSE`](./LICENSE) に定める **Custom AI Chat License（閲覧・チャット利用専用ライセンス）** が適用されます。  
公開ページでの閲覧・チャット利用および著作権者が許可したサイトへの埋め込みを除き、ソースコードやデザインの無断コピー・転載・改変・再配布・商用利用は禁止されています。

---

## English

### Overview
**Custom Browser LLM** is a client-side conversational AI chat interface that runs directly in the web browser.  
Without relying on external chat APIs, it performs inference and response generation locally inside the user's browser using lightweight WebGPU / WebAssembly models, custom system prompts, and context injection.

### Key Features
* **100% Client-Side Inference:** Loads lightweight language models directly in the browser and generates responses via real-time streaming.
* **Visible Thinking Steps:** Displays real-time status pills inside the chat feed (such as analyzing queries, researching topics, and summarizing answers).
* **Flexible Customization:** Customize and save the model selection, system prompt (personality, tone, and rules), and reference knowledge directly from the built-in settings panel.
* **Responsive & Embed-Ready:** Designed to work both as a standalone web app and as an embedded floating chat widget (`iframe`) on blogs or websites.

### How to Use
1. **Start Chatting:**  
   Type your message or question into the input box at the bottom and press **Send** (or click **Load** at the top) to initialize the inference model.  
   *Note: On your first visit, downloading the model files may take a short while. Subsequent visits will start much faster using browser cache.*
2. **View Thinking Steps & Responses:**  
   Once sent, the interface displays query analysis and lookup steps before streaming the AI's response in real time.
3. **Customize Personality & Knowledge:**  
   Click the **Settings** button in the top-right corner to open the customization panel:
   * **Model Selection:** Switch between lightweight models (e.g., `Qwen2.5-0.5B`) depending on your device's performance.
   * **System Prompt:** Define the AI's persona, speaking style, and behavioral rules.
   * **Additional Knowledge / Notes:** Enter background information or notes for the AI to reference during conversations.
   * Click **Save & Apply** to store your configuration in the browser (`localStorage`) for subsequent messages.
4. **Reset Conversation History:**  
   Click **Clear History** inside the settings panel to clear the visible chat log and reset the conversation context.

### Recommended Environment
* **Supported Browsers:** Latest versions of Chrome, Edge, Safari, or other browsers supporting WebGPU or WebAssembly (must be accessed over HTTPS).
* **Hardware:** Because models run locally in browser memory, a PC, iPad, or smartphone with sufficient available RAM is recommended.

### Development Status & AI Disclosure
* **Development Stage:**  
  This project is currently in a **development / testing / beta stage** and may contain incomplete features, bugs, or unstable behavior. Specifications, design, and supported models are subject to change, suspension, or discontinuation without notice.
* **AI Disclosure:**  
  *AI was used in part to create this program and its related content.*

### Disclaimer
1. **No Warranty on Accuracy:** Due to the nature of generative AI, outputs may contain factual errors (hallucinations), outdated information, inaccuracies, or inappropriate content. The copyright holder and operator make no warranties regarding the accuracy, completeness, currency, usefulness, or fitness for a particular purpose of any output.
2. **Not Professional Advice (Use at Your Own Risk):** Information generated by this software is provided for general informational purposes only and does not constitute medical, legal, tax, financial, or other professional advice. Any decisions or actions taken based on AI outputs are strictly at the user's own risk.
3. **Limitation of Liability:** To the maximum extent permitted by applicable law, the copyright holder and operator shall not be liable for any direct, indirect, incidental, special, exemplary, or consequential damages (including data loss, device malfunction, browser/device memory load or overheating, network data charges resulting from downloading external models, or lost profits) arising from the use, inability to use, or malfunction of this software.
4. **Modification and Discontinuation:** The copyright holder and operator reserve the right to modify, suspend, or discontinue all or part of this software at any time without prior notice and shall not be liable for any resulting damages.
5. **Third-Party Disputes:** The copyright holder and operator assume no responsibility or liability for any disputes arising between users and third parties in connection with the use of this software.
6. **Governing Law:** These notices and disclaimers shall be governed by and construed in accordance with the laws of Japan.

### License
Use of the source code, UI design, custom prompts, and related assets in this repository is governed by the **Custom AI Chat License (View & Chat Use Only)** set forth in [`LICENSE`](./LICENSE).  
Except for viewing and using the chat on officially published pages or embedding on websites explicitly authorized by the copyright holder, unauthorized copying, reposting, modification, redistribution, or commercial use is strictly prohibited.

---

Copyright (c) 2026 lazy-commit-ny. All rights reserved.
