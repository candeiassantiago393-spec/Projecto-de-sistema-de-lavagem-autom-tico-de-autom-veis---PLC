# Programa PLC (CX-Programmer)

Projeto Ladder desenvolvido em **CX-Programmer** para o autómato **OMRON CPM1A**, implementando a lógica descrita em [`../docs/Especificacao_Tecnica.pdf`](../docs/Especificacao_Tecnica.pdf) e modelada em [`../docs/GRAFCET.pdf`](../docs/GRAFCET.pdf).

## Ficheiros

- **`Codigo_Completo.cxp`** — Projeto CX-Programmer com o programa Ladder completo (rede de instruções, tabela de I/O e configuração do PLC).
- **`Codigo_Completo.opt`** — Ficheiro de opções/configuração associado ao projeto CX-Programmer (definições do ambiente do projeto, como layout de janelas e preferências do CX-Programmer). Deve manter-se na mesma pasta que o `.cxp`.

> Estes são ficheiros binários proprietários da Omron — não se destinam a ser lidos como texto, apenas abertos com o software CX-Programmer.

## Como abrir

1. Instalar o **CX-Programmer** (Omron / CX-One).
2. Abrir `Codigo_Completo.cxp` diretamente no CX-Programmer.
3. Ligar (via cabo/adaptador) a um **PLC OMRON CPM1A** para transferir e monitorizar o programa, ou usar o simulador do CX-Programmer para testar sem hardware.

## Resumo da lógica implementada

- **Entradas (I000–I011):** arranque, emergência/reset de contadores, 4 sensores de fim de curso, 2 sensores de proximidade, 2 bits de seleção de programa, 2 entradas de moedas (1 €/2 €).
- **Saídas (10.00–10.07):** motores de escovas e de movimento (vertical/horizontal), respetivas direções, luz laranja (aviso) e luz verde (fim de ciclo).
- **Etapas (GRAFCET ? Ladder):** words internas `200.xx` a `202.xx` para os 3 programas de lavagem (75 etapas no total) e `203.xx`–`205.xx` dedicadas à sequência de emergência/segurança.
- **Seleção e preço do programa:** combinação binária de I008/I009 ? Programa 1 (1 €), Programa 2 (2 €), Programa 3 VIP (3 €).
- **Gestão de crédito:** contadores reversíveis `CNTR(12)` para moedas de 1 €/2 € (`CNT0`/`CNT1`), cálculo do crédito total em BCD (`MUL(32)` + `ADD(30)` ? `DM310`) e validação do pagamento por comparação (`CMP(20)`) antes de avançar a etapa inicial de cada programa.
- **Segurança:** entrada de emergência (I001) força estado seguro imediato; reset geral do sistema por combinação simultânea das entradas de moedas (I010 + I011); temporizador `TIM003` (3,0 s) para retoma automática por timeout.

Para o detalhe completo de endereços, tabela de registos internos e a matriz Saídas × Etapas, consultar o capítulo 9 de [`../docs/Especificacao_Tecnica.pdf`](../docs/Especificacao_Tecnica.pdf).

## Estado / limitações conhecidas

Os três programas de lavagem foram validados em contexto de aula. A lógica de emergência está implementada mas **não foi testada exaustivamente** em todos os cenários possíveis (por limitação de tempo) — ver `../docs/Relatorio_Final.pdf` para recomendações de validação adicional.
