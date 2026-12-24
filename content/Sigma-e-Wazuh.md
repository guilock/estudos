---
title: "Sigma e Wazuh — detecção open source"
tags: [soc, siem, sigma, wazuh, deteccao]
---

# 🛡️ Sigma e Wazuh — detecção open source

> [!abstract] Em 20 segundos
> Todo sistema guarda **logs** (o "diário" do que acontece). Um ==SIEM== lê esses logs procurando ataque — o ==Wazuh== é um SIEM gratuito. ==Sigma== é a **língua comum** das regras de detecção: escreve-se a regra uma vez e ela roda em qualquer SIEM. É ferramenta de trabalho diário de **analista de SOC**.

```mermaid
flowchart LR
    L["🖥️ Computadores e servidores<br/>geram logs"] --> S["🚨 SIEM (Wazuh)<br/>lê os logs"]
    R["📜 Regra Sigma (YAML)<br/>a 'receita' da detecção"] -->|conversor traduz| S
    S --> A["🔔 Alerta<br/>comportamento suspeito"]
```

## O que é (linguagem simples)
- Todo computador guarda um **diário (log)** do que acontece. Um **SIEM** lê esses logs procurando comportamento suspeito — o **Wazuh** é um SIEM gratuito e open source (o "sistema de alarme").
- Cada SIEM fala uma língua própria para escrever regras de detecção. **Sigma é a língua comum**: a regra é escrita uma vez num arquivo de texto simples (YAML) e conversores traduzem para cada SIEM.

| Peça | Papel | Analogia |
|---|---|---|
| **Wazuh** | O SIEM que lê os logs e dispara o alerta | A cozinha |
| **Sigma** | A língua comum das regras de detecção | A receita |
| **SigmaHQ** | A comunidade e a biblioteca pública de regras (+3.000) | O livro de receitas aberto |

- **SigmaHQ** é a comunidade que mantém o formato e a maior biblioteca pública de regras do mundo: o repositório **SigmaHQ/sigma** no GitHub, com **+3.000 regras** escritas por analistas do mundo inteiro.

## Por que interessa
- Analista de SOC trabalha com essas regras todo dia. Uma regra aceita no SigmaHQ é **prova pública de experiência em detecção** — qualquer pessoa pode abrir e conferir.
- **Honestidade técnica:** o Wazuh **não lê Sigma nativamente** — o valor do Sigma aqui é ser a língua de detecção + portfólio, não "colar e funcionar" no Wazuh.

## Estado verificado (22/12/2026)
- As etiquetas **"Good First Issue"** e **"Help Wanted"** existem no SigmaHQ/sigma, mas havia **0 issues abertas** com elas na checagem de 22/12 (idem pySigma).
- Isso não bloqueia: a porta de entrada clássica é **propor/criar uma regra nova** (issue do tipo "Rule Idea" ou PR direto), seguindo o CONTRIBUTING deles: fork → regra em YAML de uma técnica ==MITRE ATT&CK== sem cobertura → testes locais (`test_rules.py` + Sigma CLI) → Pull Request → revisão.

## Por onde estudar (fundamentos, sem pagar)
1. **Guia oficial "Getting Started" da SigmaHQ** (sigmahq.io) — gratuito, feito para quem parte do zero; o conversor roda no próprio navegador (edita a regra e vê a consulta mudar).
2. **Ler regras reais simples** no repositório (ex.: `whoami`, `vssadmin`) linha por linha — regra Sigma é curta; ler regra real ensina o padrão.
3. **TryHackMe:** existe o módulo "Detection Engineering for SOC" (salas Intro to Detection Engineering → Detection Rules Development → **Sigma Language** → SigHunt), mas é conteúdo **Premium**. Na trilha SOC Level 1, a sala Summit usa um Sigma Rule Builder simulado (contato leve).
4. Só depois: o guia de contribuição, ao montar a primeira regra.
