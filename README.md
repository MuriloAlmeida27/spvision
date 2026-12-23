# spvision

Identificação veicular com aprendizado de máquina: dados dois registros, eles são do mesmo veículo?

A análise completa está em [`notebooks/analise_treino_placas.ipynb`](notebooks/analise_treino_placas.ipynb), em seis etapas: dataset, exploração, pré-processamento, modelagem, avaliação e interpretação.

## Como executar

O banco `BD_Inputs_P1.db` contém placas de veículos e **não** é versionado. Informe onde ele está:

```bash
pip install -r requirements.txt
export BD_INPUTS=/caminho/para/BD_Inputs_P1.db   # Windows (cmd): set BD_INPUTS=C:\caminho\BD_Inputs_P1.db
jupyter notebook notebooks/analise_treino_placas.ipynb
```

A execução completa leva cerca de 6 minutos em 4 núcleos.
