# Fundamentação teórica

Esta página reúne uma base inicial para a discussão do projeto. O levantamento bibliográfico deverá ser ampliado durante a redação da monografia, especialmente nos temas de interação humano-computador, usabilidade e experiência do usuário.

## Flashcards e prática de recuperação

Um flashcard apresenta um estímulo e uma resposta, permitindo que o estudante tente recuperar a informação antes de consultá-la. No estudo de Roediger e Karpicke (2006), participantes que realizaram testes de recuperação apresentaram melhor retenção em avaliações posteriores do que participantes que apenas reestudaram os textos, nas condições investigadas. [Artigo e identificação bibliográfica](https://pubmed.ncbi.nlm.nih.gov/16507066/).

Para o projeto, esse fundamento orienta o fluxo de visualizar a frente do card, tentar responder e revelar o verso. Ele não estabelece que qualquer implementação de flashcards produza os mesmos efeitos.

## Distribuição temporal do estudo

Cepeda et al. (2006) sintetizaram pesquisas sobre prática distribuída e observaram que os efeitos do espaçamento dependem da relação entre os intervalos de estudo e de retenção. [Registro institucional do artigo](https://digitalcommons.usf.edu/psy_facpub/1771/).

Essa literatura fundamenta o interesse em distribuir revisões ao longo do tempo. O projeto utiliza um agendador existente para operacionalizar essa distribuição.

## Repetição espaçada e FSRS

O FSRS é um algoritmo de agendamento de repetição espaçada. Sua documentação descreve um modelo que utiliza informações sobre dificuldade, estabilidade e recuperabilidade para estimar o estado de memória e orientar revisões. [Documentação do algoritmo](https://github.com/open-spaced-repetition/awesome-fsrs/wiki/The-Algorithm).

O Flashcard App adota como direção o FSRS v6 por meio da [biblioteca ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs). O trabalho não pretende modificar o algoritmo; a investigação se concentra no aplicativo e na experiência de interação que o envolve.

## Interface e experiência do usuário

No recorte do projeto, a análise da interface deverá examinar como as pessoas identificam ações, interpretam informações e compreendem os efeitos de suas escolhas. A experiência de uso será investigada por meio de tarefas representativas e medidas de satisfação definidas no protocolo.

A fundamentação específica desses conceitos ainda deverá receber referências acadêmicas selecionadas e efetivamente consultadas. Nenhuma escala, método de pontuação ou limiar numérico é adotado por esta página.

## Relação com a pesquisa

A fundamentação orienta as escolhas do artefato, enquanto a avaliação do aplicativo deverá produzir evidências próprias sobre sua utilização. Retenção de conteúdo, satisfação e conclusão de tarefas são dimensões diferentes e precisam ser discutidas separadamente.
