# Sistema de Lavagem Automática de Automóveis — PLC OMRON CPM1A

Projeto escolar de automação industrial: conceção, especificação, modelação em **GRAFCET** e implementação em **Ladder** (CX-Programmer) de um sistema de lavagem automática de automóveis, controlado por um autómato programável **OMRON CPM1A**.

## Enquadramento

- **Escola:** Escola Secundária Emídio Navarro (Agrupamento de Escolas Emídio Navarro)
- **Curso:** Técnico de Eletrónica, Automação e Comando — 12.º PEAC
- **Disciplina / UFCD:** Automação — UFCD 6061 (Autómatos Programáveis: Aplicação Industrial)
- **Professor:** Ricardo Feio
- **Alunos:** Santiago Candeias, Ricardo Pedrosa, Ruben Pereira
- **Ano letivo:** 2025/2026 · **Data de entrega:** 12/01/2026

## Descrição geral do sistema

O sistema simula uma máquina de lavagem automática de automóveis. O PLC lê sensores de curso e de proximidade, controla os motores de movimento das escovas (horizontal/vertical) e as respetivas direções, gere a seleção e o pagamento do programa de lavagem (por moedas de 1 €/2 €) e sinaliza o estado da máquina através de duas luzes indicadoras.

**Programas de lavagem** (selecionados pelas entradas binárias I008/I009):

| Programa | Seleção (I009 I008) | Preço | Descrição |
|---|---|---|---|
| 1 — Simples | 0 0 | 1 € | Escovas lavam da frente para trás e regressam à posição inicial |
| 2 — Completo | 0 1 | 2 € | Lavagem de ida e volta (frente?trás?frente) |
| 3 — VIP | 1 1 | 3 € | Igual ao Programa 2, repetido duas vezes |

**Entradas (12)** — botão de arranque, paragem de emergência, 4 sensores de fim de curso (horizontal/vertical), 2 sensores de proximidade, 2 bits de seleção de programa e 2 entradas de moedas (1 €/2 €).

**Saídas (8)** — motores de escovas (vertical/horizontal), motores de movimento (vertical/horizontal) com as respetivas saídas de direção, luz laranja de aviso (motor em funcionamento) e luz verde de fim de ciclo.

O GRAFCET final tem **75 etapas** (38 de funcionamento normal + 37 de segurança/emergência), incluindo lógica de reset por combinação de moedas, temporizador de segurança (3 s) e retoma do ciclo a partir do ponto de interrupção. Detalhes completos em [`docs/`](docs/).

## Estrutura do repositório

```
.
??? docs/   ? Documentação do projeto (enunciado, especificação técnica, GRAFCET, relatório final)
??? plc/    ? Projeto CX-Programmer com o programa Ladder para o PLC OMRON CPM1A
```

Cada pasta tem o seu próprio `README.md` com a descrição detalhada dos ficheiros que contém:

- [`docs/README.md`](docs/README.md)
- [`plc/README.md`](plc/README.md)

## Estado do projeto

Funcionamento normal dos 3 programas validado em contexto de aula (PLC físico + monitorização de etapas no CX-Programmer). A lógica de emergência foi implementada mas não foi validada exaustivamente em todos os cenários por limitação de tempo — ver secção "Discussão dos Resultados" do relatório final para detalhes e recomendações de trabalho futuro.

## Ferramentas necessárias

- **PLC:** OMRON CPM1A
- **Software:** CX-Programmer (Omron), para abrir/editar os ficheiros da pasta `plc/`
- Leitor de PDF, para consultar a documentação em `docs/`
