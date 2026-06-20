# Analog Shop Analytics

アナログで帳簿管理をしている小さな商店・個人店向けの売上データ分析iOSアプリ。

紙の帳簿やレジ打ちで記録した売上を手軽にデジタル化し、日次・月次のトレンドや商品別の売れ行きをわかりやすく可視化します。

## 対象ユーザー

- 手書き帳簿で売上管理している個人商店・飲食店・小売店
- スマホは使えるがPCでの分析は難しいオーナー
- 既存の高額なPOSシステムを導入できない小規模店舗

## 主要機能（予定）

- **売上入力**: 日次売上・商品別売上を簡単入力
- **ダッシュボード**: 今日・今月の売上サマリーをひと目で確認
- **トレンド分析**: 日次・週次・月次の売上推移グラフ
- **商品ランキング**: 売れ筋商品・売上貢献度の可視化
- **レポート出力**: PDF/CSV形式でのデータエクスポート

## 技術スタック

- **Platform**: iOS (Swift / SwiftUI)
- **Backend**: Firebase (Firestore, Authentication, Analytics)
- **Charts**: Swift Charts
- **Minimum iOS**: iOS 17.0+

## 開発環境セットアップ

```bash
git clone https://github.com/Higashi-S/analog-shop-analytics.git
cd analog-shop-analytics
```

1. Xcodeでプロジェクトを開く
2. Firebase Console でプロジェクトを作成し `GoogleService-Info.plist` を追加
3. ビルド & 実行

## ディレクトリ構成（予定）

```
analog-shop-analytics/
├── AnalogShopAnalytics/
│   ├── App/
│   ├── Features/
│   │   ├── Dashboard/
│   │   ├── SalesEntry/
│   │   ├── Analytics/
│   │   └── Reports/
│   ├── Core/
│   │   ├── Models/
│   │   ├── Services/
│   │   └── Extensions/
│   └── Resources/
└── AnalogShopAnalyticsTests/
```

## ライセンス

MIT
