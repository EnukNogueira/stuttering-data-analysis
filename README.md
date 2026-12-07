# Análise de eventos de disfluência na fala

Escolhi um tema que conheço de perto: a gagueira. Quero entender como bloqueios, prolongamentos e repetições aparecem nos trechos anotados e como a distribuição desses eventos muda entre as bases. A proposta é analisar as anotações, não diagnosticar pessoas.

## O que já está no repositório

O [notebook inicial](python/gagueira.ipynb) lê os CSVs com Pandas, reúne os rótulos em uma tabela e os dados dos episódios em outra. Por enquanto, o notebook mostra a estrutura dos rótulos; ainda não apresenta uma análise concluída.

Na raiz estão os arquivos de rótulos e episódios do SEP-28k e do FluencyBank. As pastas [SQL](SQL) e [Power BI](PowerBI) estão reservadas para as próximas etapas; não há consultas nem painel publicados nelas.

## Sobre os dados

A fonte é a [publicação do SEP-28k e das anotações do FluencyBank](https://github.com/apple-aiml-research/ml-stuttering-events-dataset). Um mesmo trecho pode receber mais de um rótulo. Por isso, contar trechos e contar eventos são duas coisas diferentes. Também quero explicitar como vou lidar com discordâncias entre os anotadores antes de comparar frequências.

## Próximos passos

1. Conferir as chaves de episódio e manter a origem de cada registro antes de cruzar as tabelas.
2. Comparar a frequência de bloqueios, prolongamentos, repetições e interjeições, deixando claro qual é o denominador de cada comparação.
3. Levar os resultados para SQL e Power BI. A classificação com machine learning fica para depois da análise exploratória.

## Para abrir o notebook

Use Python 3 com Jupyter, Pandas, NumPy e Matplotlib. O carregamento ainda procura os CSVs em `archive/` no diretório de execução, mas eles estão na raiz deste repositório. Para executar sem editar o notebook, crie a pasta `archive/` no diretório de execução e copie para lá os quatro CSVs.
