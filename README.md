# KEGG を使った代謝パスウェイ解析

2017 年に整理した研究スクリプトです。細胞内化合物と酵素反応のネットワークを読み、NetworkX で描画します。保守していません。

## 入口

- `draw_nx.py` 化合物ネットワークの描画
- `enzyme_method.py` `enzyme.py` 酵素側の処理
- `read.py` `read_network.py` `read_affimetrix_csv.py` 入力
- `get_compounds_from_gene2.py` `get_compounds_from_pathways.py` `get_comp_from_path.py` 遺伝子と化合物の対応
- `array_reaction_data.py` `convert.py` `get_averag.py` `visualize.py` 整形と可視化
- `test.gexf` グラフのサンプル

KEGG のローカルコピーや Affymetrix の CSV は、スクリプトが期待するパスに別途置く必要があります。
