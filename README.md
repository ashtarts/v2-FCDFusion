# FCDFusion — Versão Estendida e Otimizada

## UNIVERSIDADE CATÓLICA DE PERNAMBUCO  
## Disciplina: PROCESSAMENTO DIGITAL DE IMAGENS  
## Professor: Francisco Madeiro  

Implementação em Python do método **FCDFusion** para fusão de imagens **visíveis coloridas** e **infravermelhas**, com foco em:

- **preservação de cor**
- **baixo custo computacional**
- **comparação com métodos simples de fusão**
- **avaliação por desvio de cor**
- **extensão própria do método original**

Esta versão do projeto amplia o repositório original com:
- reescrita vetorizada dos métodos principais com **NumPy**
- correções de bugs encontrados na execução
- utilitário de **benchmark**
- exportação de resultados da métrica em **TXT e CSV**
- novo método **FCDFusion_v2**, com estratégia adaptativa por região

---

## Contexto acadêmico

Este projeto foi desenvolvido como atividade da disciplina **Processamento Digital de Imagens**, da **Universidade Católica de Pernambuco**, sob orientação do professor **Francisco Madeiro**.

O trabalho tem como base a implementação, análise e extensão de um artigo científico recente da área de fusão de imagens, atendendo aos critérios do miniprojeto da disciplina.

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

## O que foi melhorado nesta versão

### 1. Vetorização dos métodos
Os métodos foram reescritos para evitar loops explícitos em Python sempre que possível, usando operações vetorizadas com **NumPy**.

Isso traz ganhos importantes de desempenho, principalmente em:
- `YIQ`
- `HSV`
- `FCDFusion`
- cálculo da métrica `color deviation`

---

### 2. Correções de bugs
Durante a execução do projeto original, alguns problemas foram identificados e corrigidos:

- uso de operações que podiam gerar **overflow**
- dependência de tipos numéricos inadequados em alguns cálculos
- melhoria de robustez na leitura e processamento dos pares de imagens
- adaptação do código para ambientes mais atuais de Python/NumPy

---

### 3. Benchmark embutido
Foi adicionado um modo de benchmark para comparar o tempo de execução dos métodos diretamente pelo terminal.

Isso permite avaliar o impacto da vetorização e comparar os métodos em diferentes máquinas.

---

### 4. Exportação da métrica em CSV
Além do arquivo `.txt`, a avaliação de **color deviation** agora também pode ser salva em **CSV**, facilitando:

- análise em planilhas
- uso com pandas
- comparação entre métodos
- geração de gráficos

---

### 5. Novo método: FCDFusion_v2
Foi implementada uma nova variação do método original, chamada **FCDFusion_v2**.

Essa versão adiciona três ideias principais:

#### a) Gamma adaptativo por região
O valor de gamma deixa de ser totalmente fixo e passa a variar conforme o brilho local da imagem visível.

- regiões escuras recebem ajuste diferente
- regiões claras recebem ajuste diferente
- isso ajuda em cenas com mistura de sombra e luz forte

#### b) Peso de fusão baseado em contraste local
O infravermelho recebe maior influência onde há mais contraste local, permitindo destacar melhor detalhes térmicos relevantes.

#### c) Suavização do mapa de fusão
É aplicado um suavizamento gaussiano para reduzir artefatos de borda e tornar a transição mais estável.

> **Observação importante:**  
> A `FCDFusion_v2` usa uma lógica **regional/adaptativa**, inspirada em análise por regiões.  
> Ela **não implementa crescimento de região clássico** com sementes e expansão por conectividade, mas segue a ideia de ajustar a fusão com base em propriedades locais da imagem.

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
├── fuse.py                 # versão original
├── fuse2.py                # versão otimizada / estendida
├── color_deviation.py      # versão original da métrica
├── color_deviation2.py     # versão otimizada / estendida da métrica
├── README.md
└── LICENSE