# MVP_Analise_de_Dados

**Tema:** relação entre desempenho acadêmico no 1º semestre, situação financeira e evasão no ensino superior em Portugal.

MVP da sprint **Análise de Dados e Boas Práticas** da Pós-graduação em Ciência de Dados e Analytics (PUC-Rio).
O trabalho faz a análise exploratória e o pré-processamento de uma base de alunos de graduação de uma instituição
de ensino superior de Portugal, com o objetivo de entender a relação da evasão com o desempenho acadêmico inicial
e com a situação financeira, e preparar os dados para uma futura classificação.

| | |
|---|---|
| **Notebook** | [`MVP_Analise_de_Dados_Yuri_Ribeiro.ipynb`](MVP_Analise_de_Dados_Yuri_Ribeiro.ipynb) |
| **Abrir no Colab** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/insanityz-15/MVP_Analise_de_Dados/blob/main/MVP_Analise_de_Dados_Yuri_Ribeiro.ipynb) |
| **Autor** | Yuri Ribeiro |
| **Entrega** | 20/12/2026 |

## Problema e perguntas

Cada linha da base é **um aluno**. O alvo `situacao` indica a situação do aluno ao fim da duração normal do curso:
*Evadido*, *Matriculado* ou *Graduado*.

- **H1:** alunos que evadiram tiveram menos unidades curriculares aprovadas no 1º semestre e maior proporção de ausência de aprovação do que os que se graduaram.
- **H2:** a situação financeira (mensalidades em dia, condição de devedor e bolsa de estudos) está associada a diferenças na proporção de evasão.

## Dados

| Item | Informação |
|---|---|
| Base | *Predict Students' Dropout and Academic Success* — [UCI Machine Learning Repository, id 697](https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success) |
| DOI | [10.24432/C5MC89](https://doi.org/10.24432/C5MC89) |
| Período | Alunos matriculados entre 2008/2009 e 2018/2019 (Instituto Politécnico de Portalegre) |
| Tamanho | 4.424 alunos × 37 colunas (36 atributos + alvo) |
| Licença | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — redistribuída aqui com atribuição |
| Arquivo | [`data/data.csv`](data/data.csv): cópia fiel do arquivo da UCI (separador `;`). SHA-256 `3ef126de5cefff26eb11fbb4237f1a1401cb64b488e2f1d598c23cedeb4c45ae` |

O notebook lê o CSV pela URL *raw* deste repositório. Se ela falhar, lê o mesmo arquivo direto do pacote oficial da UCI.
Nenhuma das fontes exige conta ou credencial.

## Como executar

1. Clique em **Open in Colab** (acima).
2. No Colab: **Ambiente de execução → Executar tudo**.

Não é preciso fazer upload de arquivos nem instalar pacotes: todas as bibliotecas já vêm no Colab.
O notebook registra as versões usadas na seção 3 e foi testado do início ao fim com Python 3.12, pandas 2.2,
NumPy 1.26, Matplotlib 3.8, seaborn 0.13 e scikit-learn 1.5 (versões mínimas indicadas em
[`requirements.txt`](requirements.txt)). A única operação aleatória, a divisão treino/teste, usa `SEED = 42`.

## Estrutura do repositório

```
MVP_Analise_de_Dados/
├── MVP_Analise_de_Dados_Yuri_Ribeiro.ipynb   # relatório: código, resultados, interpretações e decisões
├── data/
│   └── data.csv                       # base original da UCI (CC BY 4.0)
├── requirements.txt                   # dependências para execução fora do Colab
└── README.md
```

## Estrutura do notebook

1. Problema e perguntas (H1, H2)
2. Fonte e dicionário das variáveis
3. Ambiente e carregamento
4. Análise exploratória: qualidade, estatísticas descritivas e Figuras 1 a 6
5. Pré-processamento e decisões D1 a D5, com comparação de alternativas e verificações antes e depois
6. Respostas às hipóteses, limitações e próximos passos
7. Checklist de entrega
8. Referências
9. Declaração de uso de IA

## Principais resultados

- **Dois problemas de qualidade que não aparecem como `NaN`.** A nota média 0 coincide exatamente com "nenhuma unidade aprovada" (é uma média indefinida, não uma nota). E os 180 alunos sem nenhuma unidade inscrita são todos do curso 171, um registro curricular ausente (75 deles constam como graduados).
- **H1, compatível com os dados.** Mediana de 2 unidades aprovadas no 1º semestre entre evadidos, contra 6 entre graduados. Depois de corrigir o curso 171, 36,7% dos evadidos e 0,1% dos graduados não tiveram nenhuma aprovação.
- **H2, compatível com os dados.** 86,6% dos alunos com mensalidades em atraso evadiram, contra 24,7% dos que estavam em dia. Ressalva: a fonte não informa quando as variáveis financeiras foram registradas, então a associação não indica causa.
- **Duas visões de atributos.** A visão retrospectiva usa todas as variáveis; a candidata a alerta após o 1º semestre (`X_alerta_precoce`) exclui o 2º semestre e os indicadores financeiros de temporalidade desconhecida.
- **Preparação sem vazamento.** Divisão estratificada 80/20 antes de qualquer ajuste. Imputação, padronização e one-hot (com categorias raras agrupadas: 239 → 109 colunas) aprendidos apenas no treino.

## Referências

- Realinho, V.; Machado, J.; Baptista, L.; Martins, M. V. (2022). *Predicting Student Dropout and Academic Success*. Data, 7(11), 146. [doi:10.3390/data7110146](https://doi.org/10.3390/data7110146)
- Realinho, V.; Vieira Martins, M.; Machado, J.; Baptista, L. (2021). *Predict Students' Dropout and Academic Success* [dataset]. UCI Machine Learning Repository. [doi:10.24432/C5MC89](https://doi.org/10.24432/C5MC89)

## Uso de IA

Foi utilizado um assistente de Inteligência Artificial (IA) como apoio na elaboração deste trabalho. Os detalhes estão na seção 9 do notebook.
