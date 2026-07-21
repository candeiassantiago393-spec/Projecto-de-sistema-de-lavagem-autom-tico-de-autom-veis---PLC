# Documentação

Documentação técnica e pedagógica do projeto, do enunciado inicial até ao relatório final.

## Ficheiros

### [`Enunciado_do_Projeto.pdf`](Enunciado_do_Projeto.pdf)
Enunciado fornecido pelo professor (UFCD 6061 — Autómatos Programáveis: Aplicação Industrial). Define o âmbito do trabalho, os objetivos, a tabela de entradas/saídas exigida, os 3+1 programas de lavagem a implementar, as condições de funcionamento, os entregáveis, os critérios de avaliação (documento de especificação 20%, GRAFCET 25%, programa Ladder 35%, relatório 10%, criatividade/desafio extra 10%) e o prazo de entrega.

### [`Especificacao_Tecnica.pdf`](Especificacao_Tecnica.pdf)
Documento de especificação técnica elaborado pelo grupo (13 páginas). Contém:
- Descrição funcional detalhada de cada uma das 12 entradas (I000–I011) e das 8 saídas (10.00–10.07);
- Lógica de seleção de programa e preços por combinação binária de I008/I009;
- Estrutura global do GRAFCET (75 etapas: 38 de funcionamento + 37 de emergência) e a matriz Saídas × Etapas;
- Mapeamento das words internas usadas (200.xx a 205.xx);
- Condições de arranque, comportamento em emergência/retoma e sinalização;
- Gestão de crédito: contadores de moedas (`CNTR(12)`), cálculo do valor total (`MUL(32)`/`ADD(30)`), validação de pagamento (`CMP(20)`) e temporizador de segurança (`TIM003`), com tabela de endereços internos (DM105, DM300, DM310, CNT0, CNT1).

Este é o documento de referência mais completo para entender a lógica implementada em `plc/`.

### [`GRAFCET.pdf`](GRAFCET.pdf)
Diagrama GRAFCET completo do sistema (versão final), representando graficamente as 75 etapas, transições e receptividades descritas na especificação técnica. É um ficheiro de imagem/desenho — consultar em conjunto com o capítulo 7 (*Estrutura Global do GRAFCET*) da `Especificacao_Tecnica.pdf` para o significado de cada etapa (200.xx / 201.xx / 202.xx = programas; 203.xx / 204.xx / 205.xx = emergência).

### [`Relatorio_Final.pdf`](Relatorio_Final.pdf)
Relatório técnico final (6 páginas): enquadramento e objetivos, materiais e procedimento de desenvolvimento, notação usada, resumo funcional, tabela de entradas/saídas, segurança e reset, resultados obtidos nos testes em contexto de aula, e discussão/conclusão com recomendações de trabalho futuro (nomeadamente validação mais exaustiva dos cenários de emergência e retoma).

## Como ler esta documentação

Ordem de leitura recomendada: `Enunciado_do_Projeto.pdf` ? `Especificacao_Tecnica.pdf` ? `GRAFCET.pdf` ? `Relatorio_Final.pdf`. O programa Ladder correspondente está em [`../plc/`](../plc/).
