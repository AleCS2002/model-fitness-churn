# Model Fitness: quais clientes têm mais risco de sair e como retê-los?

Análise dos perfis de 4.000 clientes de uma rede de academias para prever a saída, segmentar o público e propor ações de retenção. Projeto do bootcamp de Análise de Dados da TripleTen.

## Principais resultados
- A taxa de saída no mês foi de **26,5%** (1.061 de 4.000 clientes).
- A regressão logística teve **92,2%** de acurácia, **85,4%** de precisão e **82,8%** de sensibilidade.
- Dois grupos, com **52,6%** e **45,0%** de saída, concentram **78%** das saídas.
- A saída é de **42,3%** nos contratos de 1 mês, contra **2,4%** nos de 12 meses.

## Dados
| Arquivo | Conteúdo |
|---|---|
| `gym_churn_us.csv` | 4.000 clientes e 14 colunas: perfil, contrato, frequência, gastos adicionais e saída (`churn`) |

## Metodologia
1. **Conferência:** verificação de ausentes, duplicatas e tipos.
2. **Análise exploratória:** comparação entre quem saiu e quem ficou, distribuições e correlações.
3. **Previsão:** regressão logística e floresta aleatória, com 80% dos dados para treino, 20% para validação e validação cruzada de 5 partições.
4. **Segmentação:** dendrograma (método de Ward) e K-means com 5 grupos.

## Resultados
![Taxa de saída por grupo de clientes](images/churn_por_grupo.png)

| Modelo (validação) | Acurácia | Precisão | Sensibilidade |
|---|---|---|---|
| Regressão logística | 92,2% | 85,4% | 82,8% |
| Floresta aleatória | 91,6% | 83,9% | 81,8% |

Prever que ninguém sai daria 75,2% de acurácia.

| Grupo | Traço marcante | Clientes | Taxa de saída |
|---|---|---|---|
| 4 | Menor frequência e pouco tempo de casa | 1.108 | 52,6% |
| 0 | Não moram nem trabalham perto | 545 | 45,0% |
| 2 | Vieram por indicação de amigos | 642 | 24,8% |
| 1 | Maior frequência | 768 | 6,9% |
| 3 | Contratos longos | 937 | 2,2% |

## Conclusão
Concentrar a retenção nos grupos 4 e 0:

- criar um programa de boas-vindas, pois a saída é de 61% entre quem tem até 1 mês de casa, contra 9% entre os demais;
- acompanhar a frequência e contatar clientes com alta probabilidade de saída;
- testar incentivos para contratos de 6 ou 12 meses;
- avaliar opções flexíveis para quem está longe da academia.

## Limitações
- As relações observadas não provam causa; as ações devem ser validadas, por exemplo, com teste A/B.
- É preciso confirmar se a frequência do mês atual e os meses restantes de contrato estão disponíveis antes da saída.
- Os dados não permitem avaliar como o comportamento varia ao longo de vários meses ou estações.

## Tecnologias
Python · pandas · NumPy · Matplotlib · Seaborn · scikit-learn · SciPy · Jupyter Notebook

## Como executar
```bash
pip install -r requirements.txt
jupyter notebook model_fitness_churn.ipynb
```

## Autor
**Alexandre de Carvalho Silva** · [GitHub](https://github.com/AleCS2002)
