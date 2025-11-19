# 📊 Análise de Rendimentos - Trabalho em Plataformas Digitais

Análise de dados da PNAD Contínua (IBGE) sobre trabalho em plataformas digitais de transporte e entrega (2022-2024).

## 🎯 Objetivo

Comparar rendimentos médios entre diferentes setores econômicos e modalidades de trabalho (plataformas digitais vs tradicional), analisando o impacto da escolaridade e outros fatores socioeconômicos.

## 📁 Estrutura do Projeto

```
trabalho_big_data/
├── analise_rendimentos_setores.ipynb   # Notebook principal ⭐
├── csv/                                 # 35 tabelas CSV do IBGE
├── resultados/                          # Outputs (CSVs e PNGs)
├── README.md                            # Este arquivo
└── TABELAS_DOCUMENTACAO.md              # Referência das tabelas
```

## 📊 Dados

- **Fonte:** IBGE - PNAD Contínua (Estatísticas Experimentais)
- **Período:** 2022 (4º trimestre) e 2024 (3º trimestre)
- **Tabelas:** 35 tabelas CSV
- **Ocupações:** Motoristas (auto/moto) e trabalhadores de entrega
- **URL:** https://sidra.ibge.gov.br/

## 🚀 Como Executar

### Pré-requisitos

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Execução

**Interface gráfica (recomendado)**
```bash
jupyter notebook analise_rendimentos_setores.ipynb
```
Depois: `Kernel → Restart & Run All`

**Linha de comando**
```bash
jupyter nbconvert --to notebook --execute \
  analise_rendimentos_setores.ipynb \
  --output analise_executado.ipynb
```

## 📈 Análises Realizadas

### Análises Básicas (3)

#### 1. Rendimentos por Ocupação
Comparação entre motoristas (auto/moto) e entregadores.

**Principais achados:**
- Plataforma de entrega: R$ 3.322
- Motoristas automóvel: R$ 2.574
- Motoristas motocicleta: R$ 1.809
- Diferença de 84% entre maior e menor

#### 2. Impacto da Escolaridade
Análise do prêmio educacional.

**Principais achados:**
- **Prêmio educacional: +256%**
- Superior completo (R$ 6.043) vs Sem instrução (R$ 1.698)
- Educação é o fator mais determinante

#### 3. Distribuição por Setor
Penetração de plataformas nos setores econômicos.

**Principais achados:**
- 1.654 mil trabalhadores em plataformas (1,87% do total)
- Maior concentração: Transporte e correio
- Rendimentos **16,9% menores** que tradicional (média)

### 🏆 Análises Top (5) - NOVAS!

#### 🥇 1. Evolução da Informalidade (2022-2024)
Análise temporal da precarização do trabalho.

**Principais achados:**
- Taxa de informalidade em plataformas vs tradicional
- Evolução da proteção social (2022→2024)
- Trabalhadores desprotegidos: contagem e tendência

#### 🥈 2. Desigualdade de Gênero e Raça
Composição demográfica dos trabalhadores.

**Principais achados:**
- Distribuição por gênero em plataformas
- Gap de participação entre homens e mulheres
- Evolução temporal (2022→2024)

#### 🥉 3. Controle Algorítmico
Dados únicos sobre autonomia real dos trabalhadores.

**Principais achados:**
- Formas de dependência das plataformas
- Influência sobre jornada de trabalho
- Intensidade de controle por categoria

#### 💼 4. Produtividade por Hora
Relação entre jornada e rendimentos.

**Principais achados:**
- Rendimento/hora por ocupação
- Eficiência: mais horas ≠ maior rendimento/hora
- Identificação de pontos de saturação

#### 🎓 5. ROI da Educação (Expandida)
Retorno marginal de cada nível educacional.

**Principais achados:**
- Retorno marginal por transição educacional
- Maior salto: conclusão do superior (+151%)
- Trajetória completa de crescimento de rendimentos

## 📁 Resultados Gerados

Ao executar, a pasta `resultados/` é criada com **15 arquivos**:

**Dados (CSV) - 7 arquivos:**
- `rendimentos_por_ocupacao.csv`
- `rendimentos_por_escolaridade.csv`
- `distribuicao_por_setor.csv`
- `evolucao_informalidade.csv` 🆕
- `genero_evolucao.csv` 🆕
- `produtividade_analise.csv` 🆕
- `roi_educacao_marginal.csv` 🆕

**Visualizações (PNG, 300 DPI) - 8 arquivos:**
- `ocupacao_rendimentos.png`
- `escolaridade_rendimentos.png`
- `setores_distribuicao.png`
- `informalidade_evolucao.png` 🆕
- `genero_distribuicao.png` 🆕
- `controle_algoritmico.png` 🆕
- `produtividade_hora.png` 🆕
- `roi_educacao_expandido.png` 🆕

## 🔍 Principais Conclusões

### Análises Básicas:
1. **Educação é determinante:** +256% de retorno para superior completo
2. **Plataformas transformaram o mercado:** 1,87% da força de trabalho
3. **Desigualdade entre ocupações:** Diferença de 84% em ocupações similares
4. **Rendimentos em plataformas:** 16,9% menores que tradicional (média)

### 🏆 Análises Top Adicionais:
5. **Informalidade:** Evidências de precarização no trabalho em plataformas
6. **Desigualdade de gênero:** Gap significativo entre homens e mulheres
7. **Controle algorítmico:** Plataformas exercem controle extensivo
8. **Produtividade:** Mais horas trabalhadas ≠ maior rendimento/hora
9. **ROI educação:** Maior retorno na conclusão do ensino superior

## 💡 Recomendações

1. Investir em educação e qualificação
2. Regulamentar trabalho em plataformas
3. Incentivar setores de alta produtividade
4. Facilitar mobilidade social entre ocupações

## 🛠️ Tecnologias

- Python 3.x
- pandas - Manipulação de dados
- numpy - Operações numéricas
- matplotlib - Visualizações
- seaborn - Visualizações estatísticas
- Jupyter Notebook

## ⚠️ Notas Importantes

- **Dados experimentais:** Estatísticas em fase de teste do IBGE
- **Período limitado:** Apenas 2022 e 2024 disponíveis
- **Agregação nacional:** Sem desagregação por estado
- **Valores monetários:** Em Reais (R$) correntes
- **Trabalhadores:** Em milhares de pessoas

## 📚 Documentação Adicional

- **TABELAS_DOCUMENTACAO.md** - Descrição das 35 tabelas IBGE

## 🔗 Links Úteis

- [SIDRA - Sistema IBGE](https://sidra.ibge.gov.br/)
- [PNAD Contínua](https://www.ibge.gov.br/estatisticas/sociais/trabalho/17270-pnad-continua.html)

---

**Última atualização:** 2025-11-18
**Versão:** 2.0 - Análise completa com Top 5 + 3 análises básicas (8 análises totais)
