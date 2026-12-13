# Framework de Projeto para Sistemas Embarcados em Veículos de Competição

[English](README.md) · **Português**

Um framework para desenvolver **sistemas eletrônicos embarcados de baixa tensão em veículos de
competição universitária** (Baja SAE Brasil, Fórmula SAE, Formula Student e similares), pensado para
que o projeto sobreviva à troca anual de integrantes da equipe.

Este repositório reúne o próprio framework (processo, modelos de artefatos e regras de adaptação) e o
Trabalho de Formatura (TCC) que o propõe e o aplica. A aplicação de referência, o sistema de aquisição
de dados e telemetria CAN da Equipe Poli Baja, está em
[**baja-can-telemetry**](https://github.com/competition-embedded-framework/baja-can-telemetry).

> **Situação:** em andamento. Os documentos do framework, os modelos de artefatos e o PDF do TCC serão
> publicados aqui assim que as versões finais forem aprovadas.

## Por quê

Equipes universitárias de competição renovam boa parte dos integrantes a cada temporada. Na eletrônica
embarcada isso costuma significar que cada grupo novo recomeça do zero: requisitos, decisões de projeto
e resultados de ensaio vão embora com quem os produziu. O framework torna esse conhecimento explícito e
rastreável, para que a próxima equipe herde uma linha de base em vez de uma folha em branco.

## O framework em resumo

O desenvolvimento é organizado em **sete fases**:

1. **Pré-requisitos:** escopo, partes interessadas, regulamento da competição, restrições da equipe
2. **Arquitetura e topologia:** decomposição do sistema, módulos, barramentos (por exemplo, CAN)
3. **Hardware e firmware**
4. **Software e interfaces**
5. **Alimentação elétrica**
6. **Validação:** ensaios de bancada e de pista, injeção de falhas
7. **Documentação:** uma linha de base que a próxima equipe consegue retomar

As fases são ligadas por:

- **Critérios de transição:** o que precisa estar pronto antes de passar à fase seguinte
- **Uma matriz de rastreabilidade:** cada requisito ligado ao seu projeto e ao seu ensaio
- **Registros de decisão:** por que cada escolha foi feita e o que foi descartado
- **Modelos de artefatos** e **regras de adaptação** que ajustam o processo ao tamanho da equipe

Os requisitos ambientais e os ensaios se apoiam na família **ISO 16750** e no regulamento da
categoria. O framework foi construído segundo a **Design Science Research Methodology (DSRM)**.

## Conteúdo previsto

| Pasta | O que vai ter |
|---|---|
| `framework/` | Descrição das fases, critérios de transição, regras de adaptação |
| `templates/` | Modelos de artefatos: requisitos, matriz de rastreabilidade, registros de decisão, relatórios de ensaio |
| `thesis/` | PDF do TCC (também anexado a uma Release do GitHub) e como citar |

## Trabalho de Formatura

*Desenvolvimento e aplicação de um framework de projeto para sistemas eletrônicos embarcados em
veículos de competição.* Trabalho de Formatura em Engenharia Elétrica, ênfase em Eletrônica e Sistemas
Computacionais, Escola Politécnica da Universidade de São Paulo, 2026.

Orientador: Prof. Dr. Renato Machado Monaro.

## Aplicação de referência

O framework foi aplicado de ponta a ponta ao sistema de aquisição de dados e telemetria da Equipe Poli
Baja: barramento CAN, Raspberry Pi no carro, envio por 4G e painel Grafana ao vivo no box. Código,
manual e ensaios de bancada estão em
**[competition-embedded-framework/baja-can-telemetry](https://github.com/competition-embedded-framework/baja-can-telemetry)**.

## Use com um assistente de IA

O **[edf-plugin](https://github.com/competition-embedded-framework/edf-plugin)** transforma o
framework em skills, modelos de artefatos, perfis de competição (Baja, Fórmula, drones, foguetes,
aberto a qualquer categoria), um módulo de segurança opcional e um servidor MCP com verificações
determinísticas (auditoria da rastreabilidade, critérios de transição, próximo identificador livre,
cobertura). No Claude Code:

```
/plugin marketplace add competition-embedded-framework/edf-plugin
/plugin install edf@competition-embedded-framework
```

## Como citar

Use o botão **"Cite this repository"** do GitHub (gerado pelo [`CITATION.cff`](CITATION.cff)), ou:

> GUTIRREZ, Calebe Mignella; TIBANA, Rodrigo Massao. *Desenvolvimento e aplicação de um framework de
> projeto para sistemas eletrônicos embarcados em veículos de competição*. Trabalho de Formatura
> (Engenharia Elétrica) — Escola Politécnica, Universidade de São Paulo, São Paulo, 2026.

**Palavras-chave:** sistemas embarcados, framework de projeto, veículos de competição, Baja SAE,
Fórmula SAE, Formula Student, rastreabilidade de requisitos, engenharia de sistemas, ISO 16750,
aquisição de dados, telemetria, Design Science Research.

## Autores

- **Calebe Mignella Gutirrez** — [CalebeMG](https://github.com/CalebeMG)
- **Rodrigo Massao Tibana** — [massaotibana](https://github.com/massaotibana)

## Licença

Documentos e modelos: [CC BY-NC-SA 4.0](LICENSE). Use e adapte para a sua equipe, sem fins
comerciais, dando o crédito aos autores e mantendo a mesma licença nas adaptações. Uso comercial
só com autorização dos autores.
