# Enhanced LA-Bench Experimental Protocol Generator

本リポジトリは、**LA-Bench: Laboratory Automation Benchmark**  
（https://github.com/lasa-or-jp/la-bench）で公開されているベースライン実装を基に、  
独自の改良を加えた実験手順生成モデルです。

本リポジトリは原著作物の MIT ライセンスに従い公開されています。  
本コードは LA-Bench 2025 コンペティション参加時の実装をベースに、コンペ終了後に整理・公開したものです。

---

## 1. Overview

本プロジェクトでは、LA-Bench のベースラインモデルを拡張し、  
以下の観点で性能向上を図っています：

- 実験手順の一貫性・再現性の向上  
- 生成プロトコルの具体性（パラメータ・条件の数値明示）強化  
- LA-Bench README の採点基準（General / Specific）の反映  
- 自己採点（Verifier）からの改善ループ（Fixer）の導入  
- JSONL 出力・ログ出力を含む推論パイプラインの整理  

---

## 2. Original Repository (Credit)

本実装は以下のオリジナルリポジトリを基にしています：

**LA-Bench: Laboratory Automation Benchmark (MIT License)**  
https://github.com/lasa-or-jp/la-bench

本リポジトリは、MIT ライセンス条件に従い派生物として公開しています。

---

## 3. What’s Improved

本リポジトリで追加・改善した主な点：

- Planner / Drafter / Verifier / Fixer / Lint から構成される 5 段階パイプラインを新設  
- LA-Bench README の採点基準（General / Specific）をプロンプトへ反映  
- ステップ数・文数の制約を後処理で保証（最大50ステップ、1ステップ10文以内）  
- OpenAI SDK v1 に基づく型安全な `parse` API + Pydantic モデル  
- JSONL でのバッチ推論・ログ出力の追加  

---

## 4. Repository Structure

```
your-repo/  
├── src/  
│   ├── generate.py          # Planner → Drafter → Verifier → Fixer → Lint  
│   ├── evaluator.py         # 評価スクリプト  
│   ├── prompts/             # プロンプト（任意）  
│   └── utils/               # 補助関数  
├── data/  
│   ├── example/  
│   └── public_test/  
├── outputs/  
│   └── results.jsonl  
├── requirements.txt  
└── README.md  
```

---

## 5. Environment

Python **3.10 以上**を推奨します。

### 主な依存ライブラリ

```
openai  
pydantic  
tqdm  
numpy  
```

### 環境構築

```
pip install -r requirements.txt  
```

### OpenAI API キーの設定

```
export OPENAI_API_KEY="sk-..."  
```

### モデル設定（任意）

```
export GEN_MODEL="gpt-5"  
export VER_MODEL="gpt-4.1"  
export GEN_TEMP="0.3"  
export GEN_TOPP="0.9"  
```

---

## 6. How to Run

### 1. データセットの配置

```
data/  
  example/  
  public_test/  
  private_test/   # 必要なら  
```

### 2. 推論の実行

```
python src/generate.py \
    --input data/public_test/input.jsonl \
    --output outputs/results.jsonl \
    --model gpt-4.1
```

### 3.（任意）評価の実行

```
python src/evaluator.py \
    --pred outputs/results.jsonl \
    --gold data/public_test/gold.jsonl
```

---

## 7. Implementation Details (Improved Baseline)

本リポジトリでは、以下の **5 段階 RCA パイプライン**を設計し、  
生成手順の精度と採点基準との整合性を向上させています。

### 1. Planner（仕様抽出）
- instruction, mandatory_objects, source_protocol_steps から  
  **PlannerSpec（仕様 JSON）** を生成  
- 不足情報の補完・数値化で後段の一貫性を強化

### 2. Drafter（手順生成）
- LA-Bench README の General / Specific Criteria をプロンプトに明示  
- ステップ数・文数制約、条件数計算、マスターミックス原則などを強制

### 3. Verifier（採点）
- General（5点）+ Specific（5点）による採点  
- `JudgeFeedback` として **不足項目 / 弱点ステップ / 修正指示** を返す

### 4. Fixer（改善ループ）
- Verifier の修正指示に従い必要最小限のリライト  
- 最大 3 回の再評価でスコア改善を試行

### 5. Lint & Normalize（後処理）
- 単位（µL, mL, °C, 分, 秒）などの正規化  
- 全角数字の半角化  
- 文末句点の統一  
- SC/SAFE/OBS/REC タグの除去  
- 最大 50 ステップに調整し、ID を再採番

---

## 8. License

本リポジトリは MIT ライセンスの下で公開されています。  
詳細は `LICENSE` をご参照ください。

Original code licensed under MIT License by Laboratory Automation Association.

---