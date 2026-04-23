# FCDFusion — Versão Estendida e Otimizada

Implementação em Python do método **FCDFusion** para fusão de imagens **visíveis coloridas** e **infravermelhas**, com foco em:

- preservação de cor
- baixo custo computacional
- comparação com métodos simples de fusão
- avaliação por desvio de cor
- extensão própria do método original

Esta versão do projeto amplia o [repositório original](https://github.com/HeasonLee/FCDFusion) com melhorias práticas de implementação e uma extensão do método base.

---

## Contexto acadêmico

Este projeto foi desenvolvido como atividade da disciplina **Processamento Digital de Imagens**, da **Universidade Católica de Pernambuco**, sob orientação do professor **Francisco Madeiro**.

O trabalho foi baseado na implementação, análise e extensão de um artigo científico recente da área de fusão entre imagens visíveis e infravermelhas, atendendo aos critérios do miniprojeto da disciplina.

---

## Artigo base

Este projeto foi desenvolvido a partir do artigo:

**FCDFusion: A fast, low color deviation method for fusing visible and infrared image pairs**  
**Autores:** Hesong Li, Ying Fu  
**Periódico:** Computational Visual Media  
**Ano:** 2025

---

## Objetivo do projeto

O objetivo é fundir pares de imagens:
- uma imagem **visível** (RGB/BGR)
- uma imagem **infravermelha**

gerando uma imagem final que:
1. preserve a aparência cromática da imagem visível;
2. incorpore informações relevantes do infravermelho;
3. execute com baixo custo computacional.

Além de reproduzir o método do artigo, esta versão propõe melhorias de implementação e uma extensão própria chamada **FCDFusion_v2**.

---

## Melhorias realizadas nesta versão

As principais melhorias implementadas neste projeto foram:

- **Melhorar a velocidade do código**
- **Corrigir bugs encontrados durante a execução**
- **Implementar um método chamado FCDFusion_v2, como uma extensão do método original, usando uma estratégia adaptativa por regiões inspirada no conceito de segmentação por crescimento de região discutido em sala**

Essas melhorias foram pensadas para ir além da simples reprodução do artigo, trazendo contribuição prática ao projeto por meio de otimização, correção de problemas reais de execução e proposta de extensão da técnica original.

---

## Descrição das melhorias

### 1. Melhoria de velocidade
Os métodos principais foram reescritos com melhor aproveitamento de operações vetorizadas em **NumPy**, reduzindo a dependência de loops explícitos em Python.

Isso permitiu melhorar o desempenho principalmente em:
- `YIQ`
- `HSV`
- `FCDFusion`
- cálculo da métrica `color deviation`

---

### 2. Correção de bugs
Durante os testes e execuções do código, foram encontrados e corrigidos problemas relacionados a:

- operações que podiam gerar **overflow**
- dependência de tipos numéricos inadequados em alguns cálculos
- compatibilidade com versões mais recentes de bibliotecas
- maior robustez no processamento dos pares de imagens

---

### 3. Implementação do FCDFusion_v2
Foi implementada uma nova variação do método original, chamada **FCDFusion_v2**.

Essa versão foi desenvolvida como uma **extensão do FCDFusion**, incorporando uma lógica adaptativa por regiões, inspirada no conceito discutido em sala sobre **segmentação por crescimento de região**.

Na prática, essa versão busca:
- ajustar a fusão de forma mais adaptativa conforme o brilho local da imagem;
- considerar diferenças regionais entre áreas claras e escuras;
- explorar melhor detalhes relevantes do infravermelho em regiões específicas;
- suavizar transições para reduzir artefatos.

> Observação: o `FCDFusion_v2` foi inspirado na ideia de análise regional discutida em sala, servindo como uma extensão conceitual do método original dentro do contexto do projeto.

---

## Métodos disponíveis

### Métodos de fusão
- `RGB`
- `YIQ`
- `HSV`
- `FCDFusion`
- `FCDFusion_v2`

### Métodos de comparação já presentes na pasta `output`
- `CNN`
- `MST-SR`
- `PIAFusion`
- `SeAFusion`

---

## Estrutura do projeto

```bash
FCDFusion/
├── figures/
│   ├── alg.png
│   ├── frame.png
│   ├── light.png
│   ├── metric.png
│   └── shadow.png
│
├── input/
│   ├── visible/
│   └── infrared/
│
├── output/
│   ├── RGB/
│   ├── YIQ/
│   ├── HSV/
│   ├── FCDFusion/
│   ├── FCDFusion_v2/
│   ├── CNN/
│   ├── MST-SR/
│   ├── PIAFusion/
│   └── SeAFusion/
│
├── fuse.py
├── fuse2.py
├── color_deviation.py
├── color_deviation2.py
├── README.md
└── LICENSE