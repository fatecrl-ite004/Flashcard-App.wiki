# Modelagem e protótipos

A modelagem conecta as necessidades do projeto às interações e à organização da solução. Os artefatos devem permitir compreender o que se pretende construir e acompanhar a relação entre requisitos, decisões e evidências.

## Casos de uso

O repositório registra dez casos de uso, cobrindo inicialização, onboarding, biblioteca, importação, detalhes e configurações de decks, exclusão, sessão de estudo, preferências globais e visualização de cards com sinalização.

Esses documentos descrevem caminhos principais, alternativas e situações de erro. [Catálogo de casos de uso](https://github.com/fatecrl-ite004/Flashcard-App/tree/e85733624646286b92b6e070fbe696d016224c57/docs/use-cases).

## Fluxos de interação

A biblioteca é a raiz de navegação. O estudo parte de um deck aberto e envolve preparação, apresentação do card, revelação da resposta, avaliação e conclusão.

A avaliação de cada card deve ser confirmada pelo armazenamento antes do avanço. Ao concluir a sessão, o aplicativo encerra o acesso ao desfazer daquela sessão e apresenta a síntese. A ação de estudar mais inicia uma nova sessão, conforme a revisão documental de 31 de outubro de 2026.

## Protótipos

O [arquivo Android no Figma](https://www.figma.com/design/iu8EH2Uky9EOuJXkceBKvU/Flashcard-App) é o ambiente de prototipação identificado no projeto.

A inspeção registrada em **31 de outubro de 2026** descreve 19 quadros vazios. Trata-se de uma fotografia histórica do arquivo, não de uma verificação atual do Figma. O inventário e os fluxos documentados não demonstram que exista um protótipo navegável validado.

## Modelagem estrutural

O repositório também contém propostas de organização do domínio, dos dados e das responsabilidades da interface. Na apresentação acadêmica, esses modelos ajudam a explicar como o estudo e a preservação do progresso serão sustentados pela solução.

- [Arquitetura](https://github.com/fatecrl-ite004/Flashcard-App/tree/e85733624646286b92b6e070fbe696d016224c57/docs/architecture).
- [Modelo do domínio](https://github.com/fatecrl-ite004/Flashcard-App/blob/e85733624646286b92b6e070fbe696d016224c57/docs/architecture/domain/domain-model.md).
- [Modelo de dados](https://github.com/fatecrl-ite004/Flashcard-App/blob/e85733624646286b92b6e070fbe696d016224c57/docs/architecture/persistence/data-model.md).

## Evidência e limites

A revisão documental mapeia os 27 requisitos funcionais ativos da Fase 1 e registra 44 cenários examinados contra os documentos. Esse trabalho verifica a coerência do planejamento; interação real, acessibilidade e comportamento Android ainda dependem de execução e registro.

**Fonte da síntese:** [preparação dos fluxos para o Figma, versão 1.1.0](https://github.com/fatecrl-ite004/Flashcard-App/blob/e85733624646286b92b6e070fbe696d016224c57/docs/ux/phase-1-figma-handoff.md).
