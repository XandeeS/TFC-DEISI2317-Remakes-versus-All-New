
# Fontes de Dados

## 1. Objetivo

Este documento regista as fontes de dados identificadas e analisadas durante o desenvolvimento do TFC.

O objetivo é documentar a origem dos dados, a informação disponibilizada, as limitações identificadas e a sua possível contribuição para a investigação.

A inclusão de uma fonte nesta lista não significa que tenha sido selecionada para a análise final.

## 2. Fontes analisadas

### 2.1. Video Games Sales (1980–2024) — Bhushan Divekar

- **Plataforma:** Kaggle
- **Ligação:** https://www.kaggle.com/datasets/bhushandivekar/video-game-sales-and-industry-data-1980-2024
- **Ficheiro analisado:** `Video Games Sales (1980-2024) - Raw.csv`
- **Informação:** vendas por videojogo e plataforma, género, editora, produtora, avaliações e datas de lançamento.
- **Dimensão analisada:** 64 016 registos e 14 colunas.
- **Limitações identificadas:** existem valores em falta, nomeadamente nas vendas e avaliações. Os registos representam combinações de jogos e plataformas, não necessariamente jogos únicos.
- **Utilidade potencial:** fonte candidata para a análise do desempenho comercial.

### 2.2. Metacritic Video Games Reviews — StadynR

- **Plataforma:** Kaggle / GitHub
- **Kaggle:** https://www.kaggle.com/datasets/stadynromn/metacritic-video-games-reviews-up-to-sep-2025
- **GitHub:** https://github.com/StadynR/metacritic-reviews-dataset
- **Informação:** nome do jogo, plataforma, data de lançamento, avaliação da crítica especializada, avaliação dos utilizadores, produtora, editora e género.
- **Dimensão analisada:** 36 831 registos e 13 671 títulos distintos.
- **Limitações identificadas:** existem avaliações em falta e valores não numéricos, como avaliações ainda não disponíveis. Diferentes plataformas e relançamentos podem originar registos separados.
- **Utilidade potencial:** análise da receção dos videojogos pela crítica e pelos jogadores.

Nota: as versões disponibilizadas no Kaggle e no GitHub correspondem ao mesmo projeto, não devendo ser contabilizadas como fontes independentes.

### 2.3. Video Game Sales with Ratings — Rush4ratio

- **Plataforma:** Kaggle
- **Ligação:** https://www.kaggle.com/datasets/rush4ratio/video-game-sales-with-ratings
- **Informação:** vendas globais e regionais, plataformas, género, editora e avaliações da crítica e dos utilizadores.
- **Dimensão indicada:** 16 719 registos.
- **Limitações identificadas:** a cobertura histórica termina em 2016 e existem valores em falta nas avaliações.
- **Utilidade potencial:** fonte complementar para cruzar indicadores comerciais e avaliações.

### 2.4. Steam Games Dataset — UOC / Zenodo

- **Plataforma:** Zenodo
- **Ligação:** https://zenodo.org/records/15121027
- **Ficheiro analisado:** `steam-games.csv`
- **Informação:** título, géneros, descrição, preço, desconto, data de lançamento e informação sobre avaliações.
- **Dimensão analisada:** 2 927 registos e 12 colunas.
- **Limitações identificadas:** existem registos com erros, valores em falta e datas que exigem validação. Não disponibiliza dados de vendas efetivas.
- **Utilidade potencial:** informação complementar sobre preços e avaliações dos jogos disponíveis na Steam.

## 3. Auditoria e qualidade dos dados

As fontes foram sujeitas a uma análise preliminar da sua estrutura e qualidade, incluindo:

- Número de registos e colunas;
- Identificação de valores em falta;
- Verificação de valores não numéricos;
- Análise de títulos repetidos;
- Verificação das datas e dos campos disponíveis;
- Comparação preliminar dos títulos entre diferentes fontes.

Os resultados desta auditoria devem ser interpretados tendo em conta as características e limitações de cada conjunto de dados.

## 4. Correspondência entre fontes

Foi também realizada uma comparação preliminar dos títulos existentes em diferentes conjuntos de dados.

Esta etapa permite avaliar a possibilidade de cruzar informação sobre vendas e avaliações.

A correspondência automática de títulos não garante que dois registos representem exatamente a mesma edição de um videojogo. Por esse motivo, as correspondências terão de ser validadas antes de serem utilizadas na análise final.

## 5. Critérios de classificação

A classificação dos videojogos terá em consideração a identificação explícita de cada título como:

- Jogo novo (*All-New*);
- Remake;
- Remaster.

A classificação não será feita apenas com base no nome, na franquia ou na semelhança entre títulos. Sempre que não exista informação suficiente para confirmar a categoria, o caso deverá permanecer por classificar até ser validado.

## 6. Estado da seleção

As fontes apresentadas foram identificadas e analisadas preliminarmente.

A seleção definitiva dependerá da cobertura dos dados, da sua qualidade, da possibilidade de cruzamento entre fontes e da adequação aos objetivos da investigação.

## 7. Limitações gerais

Os conjuntos de dados públicos não disponibilizam necessariamente informação sobre custos de desenvolvimento, marketing, receitas efetivas ou lucros das empresas.

Consequentemente, a análise do desempenho comercial não permitirá calcular diretamente o retorno financeiro sobre o investimento (ROI).

A utilização de vendas e avaliações será feita como um conjunto de indicadores de desempenho, sem os confundir com medidas diretas de rentabilidade.
