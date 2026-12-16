# SoluGit: Mineração e Classificação Semântica de Commits (Parte 2 da IC)

Classificação automática de commits Git em **corretivos** (correção de defeitos) e **evolutivos** (novas funcionalidades), comparando a representação clássica **TF-IDF** com embeddings semânticos **Sentence-BERT (SBERT)**.

Trabalho de **Iniciação Científica voluntária** na UTFPR, Campus Pato Branco, apresentado no **XXXI SICITE (2026)**.
Autor: Felipe Gabriel Gomes. Orientadora: Profa. Dra. Eliane De Bortoli Fávero.

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Felipe-GGomes/ic-solugit-parte-2-classificador/blob/main/IC_SoluGit_documentado.ipynb)

> Este repositório é a **Parte 2** da IC. A Parte 1 reúne os estudos de PLN (exemplos com NLTK/VADER etc.) que serviram de base.

## O problema

Equipes ágeis usam o tipo de cada commit para medir estabilidade e planejar sprints, mas a mensagem raramente diz se o commit é correção ou melhoria, e classificar tudo na mão é inviável. Heurísticas por palavra-chave (`fix`, `add`) têm boa precisão, mas pouca cobertura: muitas mensagens descrevem a mudança sem usar essas palavras (ex.: "use header properties" é uma correção, sem palavra-chave).

## Método

1. **Mineração** com PyDriller: 300 commits (150 do Flask e 150 do scikit-learn).
2. **Rotulagem automática** por palavras-chave com variações (fix, fixed, fixes...). Dos 300 commits, 203 ficaram como `indefinido` e saíram do treino. Sobraram **97 rotulados (66 corretivos e 31 evolutivos)**.
3. **Duas representações:** TF-IDF e SBERT (`all-MiniLM-L6-v2`).
4. **Três classificadores:** KNN, Naive Bayes e Regressão Logística, com validação cruzada estratificada de 5 partições (acurácia e F1 macro).
5. **Validação manual** de 117 commits, feita em planilha à parte (fora do notebook), para medir a confiabilidade da heurística.

## Resultados

Acurácia / F1 macro (validação cruzada de 5 partições):

| Classificador | TF-IDF | SBERT |
|---|---|---|
| KNN | 82,42% / 78,88% | 87,19% / 83,96% |
| Naive Bayes | 74,26% / 59,34% | **88,25% / 85,93%** |
| Regressão Logística | 68,05% / 40,49% | 76,61% / 64,51% |

- O SBERT superou o TF-IDF nos três classificadores.
- Melhor combinação: **SBERT + Naive Bayes**.
- **Validação manual (117 commits):** a concordância entre o rótulo manual e a leitura por contexto de uma IA foi de cerca de 56%, e com a heurística de palavras-chave foi menor, cerca de 45%.
- Quando a heurística rotula um commit ela acerta 89% (34 de 38), mas deixa de rotular 60 commits que a leitura manual classificou, o que mostra a baixa cobertura da abordagem por palavra-chave.

## Conteúdo do repositório

- `IC_SoluGit_documentado.ipynb`: notebook com mineração, rotulagem, TF-IDF, SBERT e comparação dos classificadores, explicado seção por seção.
- `data/commits_manuais.xlsx`: planilha da validação manual (hash, projeto, mensagem, rótulo manual como corretivo, evolutivo ou indefinido). Esta planilha é uma **revisão posterior** da rotulagem, em que alguns commits foram reavaliados também pelo código da mudança, e a versão original usada no resumo foi perdida. Por isso ela difere um pouco do que foi reportado: 118 commits rotulados (59 corretivos, 37 evolutivos e 22 indefinidos) contra 117 no resumo, e 303 linhas contra 300 commits (há mensagens repetidas no histórico dos projetos). Algumas mensagens do scikit-learn têm emojis com a codificação quebrada, porque a planilha é o arquivo original.
- `docs/SICITE2026_Resumo.pdf`: resumo submetido ao SICITE 2026.
- `docs/SICITE2026_Apresentacao.pdf`: apresentação do trabalho.

## Como rodar

Clique no botão do Colab acima e execute as células em ordem (Ambiente de execução > Executar tudo). Não precisa de GPU nem de token, pois os repositórios Flask e scikit-learn são públicos e clonados dentro do próprio Colab.

Localmente (VS Code ou Jupyter): é preciso ter Python 3 e git instalados. Abra o notebook, escolha o kernel do seu Python e execute as células em ordem. A primeira célula instala as bibliotecas (`pydriller`, `sentence-transformers`, `pandas` e `scikit-learn`) e clona os dois repositórios. O `sentence-transformers` é pesado e a instalação pode levar alguns minutos.

### Reprodutibilidade

O notebook minera sempre os **150 commits mais recentes** de cada repositório. Como Flask e scikit-learn continuam recebendo commits, rodar de novo hoje pega commits mais novos do que os do trabalho, então o número de commits rotulados e as métricas ficam **parecidos, mas não idênticos** aos da tabela acima (o SBERT com Naive Bayes continua à frente). Os arquivos gerados (`commits_dataset.csv`, `amostra_manual.csv`, `resultados_tfidf.csv` e `resultados_sbert.csv`) ficam fora do repositório justamente por mudarem a cada execução.

## Tecnologias

Python, PyDriller, pandas, scikit-learn e sentence-transformers.

## Limitações e próximos passos

- **Amostra pequena:** só 97 commits rotulados, de dois projetos.
- **Possível circularidade:** o rótulo vem das palavras-chave, que o TF-IDF pode reaprender como característica.
- **Cobertura limitada** da heurística, por isso a validação humana é essencial.
- **Continuação no TCC:** mais commits, rotulagem melhor e uma **base de conhecimento semântica** sobre o histórico (consulta em linguagem natural) para apoiar dashboards de equipes ágeis. Essa parte ainda não está neste repositório.

## Referências principais

- LEVIN, S.; YEHUDAI, A. *Boosting automatic commit classification into maintenance activities by utilizing source code changes*. PROMISE, 2017.
- REIMERS, N.; GUREVYCH, I. *Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks*. EMNLP-IJCNLP, 2019.
- SPADINI, D.; ANICHE, M.; BACCHELLI, A. *PyDriller: Python framework for mining software repositories*. ESEC/FSE, 2018.

A lista completa está em `docs/SICITE2026_Resumo.pdf`.
