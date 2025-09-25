# Function Block f1 仕様書

## 1. 概要

### 1.1 目的
数列xを入力として受け取り、設定関数 `f(x) = -5*x + 1` を適用して数列yを生成し、ファイルとして出力するFunction Blockを実装する。

### 1.2 基本情報
- **FB名**: f1
- **主要機能**: 数列変換処理
- **開発言語**: Python 3.8+
- **実行形式**: コマンドラインツール

## 2. システム構成

### 2.1 ディレクトリ構造
```
f1/
├── data.csv          # サンプル入力データ
├── func.py           # メイン実行ファイル（数列変換処理）
├── lib.py            # ユーティリティ関数ライブラリ
├── main.py           # テストコード
├── README.md         # 使用方法とドキュメント
├── requirements.txt  # 依存パッケージリスト
├── func.txt          # 抽象関数表現ファイル
└── specification.md  # 本仕様書
```

### 2.2 実行コマンド
```bash
python f1/func.py -i {input_folder} -o {output_folder}
```

## 3. 機能要件

### 3.1 入力処理
- **入力ファイル**: `{input_folder}/data.csv`
- **データ形式**: 
  - 1行目: ヘッダー "data"
  - 2行目以降: 数値データ（1行に1つの数値）

### 3.2 変換処理
- **設定関数**: `y = f(x) = -5*x + 1`
- **処理内容**: 入力数列の各要素に対して設定関数を適用

### 3.3 出力処理
- **出力ファイル**: `{output_folder}/data.csv`
- **データ形式**: 入力と同一形式（ヘッダー "data" + 数値データ）
- **抽象関数ファイル**: `{output_folder}/func.txt`
  - 内容: `y=f1(x)`

## 4. モジュール詳細仕様

### 4.1 func.py（メイン実行ファイル）
#### 責務
- コマンドライン引数の解析
- 入出力フォルダの指定受付
- 全体処理フローの制御

#### 主要関数
```python
def main():
    """Main execution function"""
    
def parse_arguments():
    """Parse command line arguments"""
    
def process_data(input_path, output_path):
    """Process data transformation"""
```

### 4.2 lib.py（ユーティリティライブラリ）
#### 責務
- ファイルI/O操作
- 数値変換処理
- 抽象関数出力

#### 必須関数
```python
def load_data(filepath):
    """Load data from CSV file
    Args:
        filepath (str): Path to input CSV file
    Returns:
        list: List of numeric values
    """
    
def save_data(data, filepath):
    """Save data to CSV file
    Args:
        data (list): List of numeric values
        filepath (str): Path to output CSV file
    """
    
def apply_function(x):
    """Apply transformation function
    Args:
        x (float): Input value
    Returns:
        float: Transformed value (y = -5*x + 1)
    """
    
def print_data(filepath):
    """Print data content to stdout
    Args:
        filepath (str): Path to CSV file
    """
    
def save_abstract_function(filepath):
    """Save abstract function expression
    Args:
        filepath (str): Path to output func.txt
    """
```

### 4.3 main.py（テストコード）
#### 責務
- 各関数の単体テスト
- 統合テストの実行

#### テスト項目
1. データ読み込み機能のテスト
2. 変換関数の正確性テスト
3. データ保存機能のテスト
4. 抽象関数出力のテスト
5. エラーハンドリングのテスト

## 5. データ仕様

### 5.1 入力データ形式（data.csv）
```
data
1
3
56
23
664
```

### 5.2 出力データ形式
#### data.csv（変換後）
- ヘッダー: "data"
- データ: 変換後の数値（各行に1つ）

#### func.txt
```
y=f1(x)
```

## 6. 非機能要件

### 6.1 パフォーマンス要件
- 10,000要素の数列を5秒以内に処理可能

### 6.2 エラーハンドリング
- 入力ファイルが存在しない場合の適切なエラーメッセージ
- 数値以外のデータが含まれる場合の例外処理
- 出力フォルダが存在しない場合の自動作成

### 6.3 ログ出力
- 処理開始・終了のログ出力
- エラー発生時の詳細ログ

## 7. 開発要件

### 7.1 コーディング規約
- **コード**: 英語で記述（変数名、関数名、コメント）
- **ドキュメント**: 日本語で記述（README.md、仕様書）
- **命名規則**: snake_case（関数名、変数名）
- **docstring**: Google Style

### 7.2 依存パッケージ
requirements.txt に以下を記載：
```
numpy>=1.20.0
pandas>=1.3.0
```

### 7.3 Python バージョン
- Python 3.8 以上

## 8. テスト要件

### 8.1 単体テスト
- 各関数の個別動作確認
- 境界値テスト
- 異常系テスト

### 8.2 統合テスト
- End-to-End の動作確認
- 大量データ処理テスト

### 8.3 テストデータ
- 正常系: 1～1000要素の数列
- 異常系: 空ファイル、不正な形式、非数値データ

## 9. 成果物

### 9.1 ソースコード
1. func.py - メイン実行ファイル
2. lib.py - ユーティリティライブラリ
3. main.py - テストコード

### 9.2 ドキュメント
1. README.md - 使用方法と概要説明
2. specification.md - 本仕様書
3. requirements.txt - 依存関係定義

### 9.3 データファイル
1. data.csv - サンプル入力データ
2. func.txt - 抽象関数表現（実行時生成）

## 10. 実装スケジュール

### Phase 1: 基本機能実装
- lib.py の基本関数実装
- func.py のメイン処理実装

### Phase 2: テスト実装
- main.py のテストコード作成
- エラーハンドリングの実装

### Phase 3: ドキュメント作成
- README.md の作成
- コメント・docstring の整備

## 11. 品質保証

### 11.1 コードレビュー項目
- PEP 8 準拠
- 型ヒントの使用
- エラーハンドリングの適切性
- テストカバレッジ 80%以上

### 11.2 受け入れ基準
1. 全テストケースの成功
2. サンプルデータでの正常動作確認
3. ドキュメントの完備
4. エラー時の適切なメッセージ出力

## 12. 注意事項

### 12.1 セキュリティ
- パスインジェクション対策
- 入力データのバリデーション

### 12.2 拡張性
- 将来的な関数変更に対応できる設計
- モジュール間の疎結合

---
*作成日: 2025年9月25日*
*バージョン: 1.0.0*