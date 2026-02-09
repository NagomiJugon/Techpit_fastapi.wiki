## 概要
筋トレの実施状況を記録するアプリケーションです  
研修で作成した成果物をAI Agent(Github Copilot)を使用して、リファクタリング・機能追加したものです
- 研修時の成果物
  - 技術スタック選定
  - トレーニング記録　登録画面作成

自分の欲しい機能をどのように実装すべきかを学習する目的で AI を使用しています

## 技術スタック選定基準
大枠となるスタックの選定基準です  
保守性の向上が主な基準となります   
- React, FastAPI  
フロントエンドとバックエンドの分離
- FastAPI  
研修で使用した[Zenn FastAPI入門](https://zenn.dev/sh0nk/books/537bb028709ab9)にて`スキーマ駆動開発（Schema-Driven Development）`という開発手法が保守性という点で優れていると思ったためです

## 技術スタック
- フロントエンド  
React（SPA構築）  
TypeScript（型安全性の確保）  
Create React App --> Vite（開発環境）  
Tailwind CSS（UI の効率的なスタイリング）  
Preline UI（UI のベースデザイン）

- バックエンド  
FastAPI（REST API の構築）  
MySQL（データベース）

- 開発ツール  
Docker（ローカル環境のみ）  
openapi-typescript（Single Source of Truth）

- AI  
GitHub Copilot（コード生成・リファクタリング）

## 機能一覧
- ダッシュボート
  - URL: `/dashboard`
  - 機能:
    - 総トレーニング日数、総セット数の表示
    - 今月・今週のトレーニング日数の表示
    - 月別トレーニング回数のグラフ（棒グラフ）
    - 部位別トレーニング回数のグラフ（ドーナツチャート）
    - 最近のトレーニング記録一覧（直近5件）
  - レイアウト
    <details>
      <summary>画像を表示</summary>
      <img alt="localhost_3001_dashboard" src="https://github.com/user-attachments/assets/cac5f426-30ae-40a1-9973-06915b922e45" />
    </details>
- トレーニング記録　登録画面
  - URL: `/workout`
  - 機能:
    - トレーニング記録の新規作成フォーム
    - 本日のトレーニング記録一覧表示
  - レイアウト
    <details>
      <summary>画像を表示</summary>
      <img alt="localhost_3001_workout" src="https://github.com/user-attachments/assets/2d6c36fe-57f9-4aa4-8c53-88a1dc1d6010" />
    </details>
- トレーニング記録　編集モーダル
  - URL: `/workout`
  - 機能:
    - 記録の更新・削除機能
  - レイアウト
    <details>
      <summary>画像を表示</summary>
      <img alt="localhost_3001_workout_edit" src="https://github.com/user-attachments/assets/29d978bd-2f73-409d-9938-3bb56530469e" />
    </details>
- トレーニング記録　履歴画面
  - URL: `/history`
  - 機能:
    - フィルター機能（カテゴリー、種目、期間指定）
    - トレーニング記録の検索
    - ページネーション機能（100件/ページ）
    - 記録の削除機能
    - 総件数・現在のページ位置の表示
  - レイアウト
    <details>
      <summary>画像を表示</summary>
      <img alt="localhost_3001_history" src="https://github.com/user-attachments/assets/9365314f-5c21-482b-adbf-c3dbf1672564" />    
    </details>
- 設定　トレーニング種別　編集画面
  - URL: `/categories`
  - 機能:
    - 新規追加
    - 編集
    - 削除
    - 一覧表示
  - レイアウト
    <details>
      <summary>画像を表示</summary>
      <img alt="localhost_3001_settings_categories" src="https://github.com/user-attachments/assets/76fbcf0a-cb53-4771-9f8d-4d2da97debcd" />
    </details>
- 設定　トレーニング種目　編集画面
  - URL: `/exercises`
  - 機能:
    - 新規追加
    - 編集
    - 削除
    - 一覧表示
  - レイアウト
    <details>
      <summary>画像を表示</summary>
      <img alt="localhost_3001_settings_exercises" src="https://github.com/user-attachments/assets/6fb953b0-18e0-40d1-b265-f3847ce7c67c" />  
    </details>
- カレンダー（月表示）
  - URL: `/calendar`
  - 機能:
    - 週表示・月表示・年表示の切り替え（共通URL）
    - カレンダー初期表示画面
    - トレーニング記録のカレンダー表示
    - 日付ごとのトレーニング記録一覧
    - 日付クリックで詳細モーダル表示
  - レイアウト
    <details>
      <summary>画像を表示</summary>
      <img alt="localhost_3001_calendar_month" src="https://github.com/user-attachments/assets/22f27a78-6f5b-4e05-97d4-4e092f5b1fcb" />    
    </details>
- カレンダー（月表示　詳細）
  - URL: `/calendar`
  - 機能:
    - 日付ごとのトレーニング記録一覧
  - レイアウト
    <details>
      <summary>画像を表示</summary>
      <img alt="localhost_3001_calendar_month_detail" src="https://github.com/user-attachments/assets/cc7fc84d-8169-4916-adb4-ce12da3b04c1" />
    </details>
- カレンダー（週表示）
  - URL: `/calendar`
  - 機能:
    - 週表示・月表示・年表示の切り替え（共通URL）
    - 日付ごとのトレーニング記録一覧
  - レイアウト
    <details>
      <summary>画像を表示</summary>
      <img alt="localhost_3001_calendar_week" src="https://github.com/user-attachments/assets/efc4ec5e-8628-40ec-a4ff-62e93c555533" />
    </details>
- カレンダー（年表示）
  - URL: `/calendar`
  - 機能:
    - 週表示・月表示・年表示の切り替え（共通URL）
    - トレーニング強度の視覚化（色分け）
    - 月をクリックで月表示画面に遷移
  - レイアウト
    <details>
      <summary>画像を表示</summary>
      <img alt="localhost_3001_calendar_year" src="https://github.com/user-attachments/assets/a2eff409-f4a3-48e5-971e-cde296753c0d" />
    </details>
## API仕様書
https://nagomijugon.github.io/Techpit_fastapi/back/docs/api-documentation.html