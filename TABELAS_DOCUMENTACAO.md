# Documentação das Tabelas IBGE - PNAD Contínua

## Sobre os Dados
**Fonte:** IBGE - Pesquisa Nacional por Amostra de Domicílios Contínua (PNAD Contínua)
**Período:** 2022 (4º trimestre) e 2024 (3º trimestre)
**Tipo:** Estatísticas Experimentais sobre Trabalho por Plataformas Digitais
**Nota:** Dados em fase de teste, usar com cautela

## Estrutura das Tabelas

Todas as tabelas seguem o padrão:
- **Nome do arquivo:** `tabela{NÚMERO}.csv`
- **URL de referência:** `https://sidra.ibge.gov.br/tabela/{NÚMERO}`
- **População-alvo:** Pessoas de 14 anos ou mais ocupadas (exceto setor público e militares)

---

## Tabelas com Dados de Rendimento (7 tabelas)

### 📊 Tabela 9393 - Rendimento Médio Mensal (Motoristas de Automóvel)
- **Variável:** Rendimento médio mensal real (R$)
- **Classificação:** Trabalho por plataforma digital (Sim/Não/Total)
- **Exemplo de dados (2024):**
  - Total: R$ 2.574
  - Com plataforma: R$ 2.766
  - Sem plataforma: R$ 2.425

### 📊 Tabela 9442 - Rendimento Médio Mensal por Nível de Instrução
- **Variável:** Rendimento médio mensal real (R$)
- **Classificações:**
  - Trabalho por plataforma digital (Sim/Não/Total)
  - Nível de instrução (Sem instrução/Fundamental/Médio/Superior)
- **Uso:** Comparar rendimentos por escolaridade

### 📊 Tabela 9447 - Rendimento Médio Mensal (Motoristas de Motocicleta)
- **Variável:** Rendimento médio mensal real (R$)
- **Classificação:** Trabalho por plataforma digital (Sim/Não/Total)
- **Foco:** Entregadores e motoboys

### 📊 Tabela 10252 - Rendimento Médio por Hora (por Nível de Instrução)
- **Variável:** Rendimento médio por hora real (R$)
- **Classificações:**
  - Trabalho por plataforma digital (Sim/Não/Total)
  - Nível de instrução
- **Uso:** Análise de produtividade por hora trabalhada

### 📊 Tabela 10254 - Rendimento por Hora (Motoristas de Automóvel + Informalidade)
- **Variável:** Rendimento médio por hora real (R$)
- **Classificações:**
  - Trabalho por plataforma digital
  - Situação de informalidade
- **Foco:** Relação entre informalidade e rendimentos

### 📊 Tabela 10256 - Rendimento por Hora (Motoristas de Motocicleta + Informalidade)
- **Variável:** Rendimento médio por hora real (R$)
- **Classificações:**
  - Trabalho por plataforma digital
  - Situação de informalidade

### 📊 Tabela 10257 - Rendimento Médio Mensal (Plataformas de Entrega por Ocupação)
- **Variável:** Rendimento médio mensal real (R$)
- **Classificação:** Tipo de ocupação (Entregadores/Outras ocupações)
- **Exemplo de dados (2024):**
  - Total: R$ 3.322
  - Entregadores: R$ 2.340
  - Outras ocupações: R$ 4.615

---

## Tabelas com Classificação por Setor/Ocupação (4 tabelas principais)

### 🏢 Tabela 9439 - Pessoas Ocupadas por Grupamento de Atividade Econômica
- **Variável:** Número de pessoas ocupadas (Mil pessoas)
- **Classificações:**
  - Trabalho por plataforma digital (Sim/Não/Total)
  - Grupamento de atividade econômica (setores)
- **⚠️ Importante:** NÃO contém dados de rendimento, apenas contagem de trabalhadores
- **Uso:** Identificar distribuição de trabalhadores por setor

### 👔 Tabela 9440 - Pessoas Ocupadas por Grupamento Ocupacional
- **Variável:** Número de pessoas ocupadas (Mil pessoas)
- **Classificações:**
  - Trabalho por plataforma digital (Sim/Não/Total)
  - Grupamento ocupacional (CBO - Classificação Brasileira de Ocupações):
    1. Diretores e gerentes
    2. Profissionais das ciências e intelectuais
    3. Técnicos e profissionais de nível médio
    4. Trabalhadores de apoio administrativo
    5. Trabalhadores dos serviços, vendedores dos comércios e mercados
    6. Trabalhadores qualificados da agropecuária, florestais, da caça e da pesca
    7. Trabalhadores qualificados, operários e artesões da construção, das artes mecânicas e outros ofícios
    8. Operadores de instalações e máquinas e montadores
    9. Ocupações elementares
- **⚠️ Importante:** NÃO contém dados de rendimento
- **Exemplo de dados (2024):**
  - Total com plataforma: 1.654 mil pessoas
  - Operadores de instalações e máquinas: 1.192 mil (72% do total)
  - Trabalhadores de serviços/vendedores: 212 mil

### 📈 Tabela 9484 - Percentual por Grupamento de Atividade Econômica
- **Variável:** Percentual de pessoas que trabalham por plataforma
- **Classificação:** Grupamento de atividade econômica
- **Uso:** Identificar setores com maior penetração de plataformas

### 📈 Tabela 9485 - Percentual por Grupamento Ocupacional
- **Variável:** Percentual de pessoas que trabalham por plataforma
- **Classificação:** Grupamento ocupacional (CBO)
- **Uso:** Identificar ocupações com maior penetração de plataformas

---

## Outras Tabelas Demográficas (24 tabelas)

### Por Características do Trabalhador
- **6698** - Motoristas de automóvel (contribuição previdenciária)
- **9429** - Dependência de plataforma (tipo de influência)
- **9430** - Influência na jornada de trabalho
- **9433** - Por sexo
- **9434** - Por grupo de idade
- **9435** - Por cor/raça
- **9436** - Por nível de instrução
- **9437** - Por posição na ocupação
- **9441** - Por tipo de plataforma
- **9444** - Motoristas de automóvel (total)
- **9446** - Motoristas de motocicleta (total)
- **9518** - Situação de informalidade
- **9642** - Contribuição previdenciária (geral)
- **9700** - Motoristas de moto (contribuição previdenciária)
- **10259** - Plataforma de entrega por nível de instrução

### Por Horas Trabalhadas
- **9443** - Média de horas trabalhadas (geral)
- **9445** - Média de horas (motoristas de automóvel)
- **9448** - Média de horas (motoristas de motocicleta)
- **10258** - Média de horas (plataforma de entrega)

### Percentuais
- **9478** - Percentual por sexo
- **9480** - Percentual por grupo de idade
- **9481** - Percentual por cor/raça
- **9482** - Percentual por nível de instrução
- **9483** - Percentual por posição na ocupação

---

## 🎯 Recomendações para Análise de Rendimentos por Setor

### ⚠️ Desafio Identificado
As tabelas com **dados de rendimento** não possuem classificação por **setor econômico**. As tabelas estão segmentadas em:
- Rendimentos: Por tipo de ocupação específica (motoristas, entregadores) e nível de instrução
- Setores/Ocupações: Apenas contagem de trabalhadores, sem rendimentos

### 💡 Abordagens Possíveis para Análise

#### Opção 1: Análise por Grupamentos Ocupacionais (Aproximação)
Usar a tabela **9440** como proxy de "setores" através dos grupamentos ocupacionais (CBO), e cruzar com dados agregados de rendimento de outras fontes ou fazer inferências baseadas nas ocupações específicas disponíveis.

#### Opção 2: Análise Focada em Ocupações Específicas
Comparar rendimentos entre:
- Motoristas de automóvel (9393)
- Motoristas de motocicleta (9447)
- Entregadores vs outras ocupações (10257)
- Diferentes níveis de instrução (9442, 10252)

#### Opção 3: Análise por Trabalho em Plataforma vs Tradicional
Comparar rendimentos entre trabalhadores de plataforma digital e trabalhadores tradicionais dentro das ocupações disponíveis.

#### Opção 4: Combinar com Dados Externos
Buscar dados complementares do IBGE (ex: PNAD geral, não apenas experimentais) que tenham rendimentos por setor econômico tradicional.

---

## 📋 Estrutura Padrão dos CSVs

Todos os arquivos CSV seguem o formato:
```
Linha 1: Título completo da tabela
Linha 2: Descrição da variável e unidade de medida
Linha 3-5: Cabeçalhos multi-nível (Nível/Cód./Anos/Classificações)
Linha 6+: Dados (geralmente apenas Brasil agregado)
Final: Fonte, Notas e Legenda
```

## 🔑 Legendas Importantes

- **"-"** = Zero absoluto (não há ocorrências)
- **"0"** = Zero resultante de arredondamento
- **"X"** = Valor inibido (sigilo estatístico)
- **".."** = Não se aplica
- **"..."** = Dado não disponível

---

## 📅 Periodicidade e Atualização

- Dados de **2022** (4º trimestre)
- Dados de **2024** (3º trimestre)
- Nova ponderação aplicada em 2025 (Nota Técnica 02/2025)
- Conceitos atualizados (Nota Técnica 04/2025)

---

**Última atualização desta documentação:** 2025-11-17
