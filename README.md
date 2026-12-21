# Gene Expression Cancer RNA-Seq

Análise exploratória de dados (EDA) de expressão gênica em câncer (RNA-Seq) feita em Python com `pandas`, `seaborn` e `matplotlib`.

## Estrutura do projeto

```text
Gene_Expression_Cancer_RNA-Seq/
├── data/
│   ├── raw/          # coloque data.csv e labels.csv aqui (ignorado pelo Git)
│   └── processed/    # saídas processadas (ignorado pelo Git)
├── notebooks/
│   └── 01_exploracao_inicial.ipynb
├── src/
├── requirements.txt
└── .gitignore
```

## Dados analisados

O notebook trabalha com dois arquivos CSV em `data/raw/`:

- `data.csv`: matriz numérica (`float64`) com **801 amostras** (`sample_0` a `sample_800`) e **20.531 genes** (`gene_0` a `gene_20530`), cerca de 125.5 MB em memória.
- `labels.csv`: classe tumoral de cada amostra (`BRCA`, `COAD`, `KIRC`, `LUAD`, `PRAD`).

Os CSVs brutos não estão versionados neste repositório.

## O que o notebook faz (recuperado do backup)

1. Carrega `data.csv` e `labels.csv` usando a primeira coluna como índice (`index_col=0`).
2. Confere o alinhamento exato dos índices (`(df.index == df_labels.index).all()` -> `True`) e une as tabelas com `df.join(df_labels)` -> shape `(801, 20532)`.
3. Verifica integridade básica:
   - Amostras sem diagnóstico (`isna().any()`): `False`
   - Campos vazios com espaços em `Class`: nenhum
   - Valores negativos na matriz numérica: `False`
   - Valores zero: `True` (**2.338.124** ocorrências no total)
4. Conta genes totalmente zerados em todas as amostras de cada tumor:
   - `BRCA`: 349
   - `COAD`: 700
   - `KIRC`: 357
   - `LUAD`: 493
   - `PRAD`: 465
5. Calcula contraste de expressão (média do tumor menos a média dos outros tumores) para destacar genes específicos em `BRCA` (topo: `gene_15589`, 9.638) e `KIRC` (topo: `gene_219`, 10.919).

> **Observação sobre a recuperação:** este repositório foi reconstruído a partir dos registros de backup locais de `01_exploracao_inicial.ipynb`. As imagens PNG em base64 e o trecho intermediário entre a análise de zeros de `BRCA` e o cálculo de contraste de `BRCA` não constavam no backup e estão sinalizados no próprio notebook.

## Como executar localmente

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab notebooks/01_exploracao_inicial.ipynb
```

Coloque `data.csv` e `labels.csv` dentro de `data/raw/` antes de rodar as células.
