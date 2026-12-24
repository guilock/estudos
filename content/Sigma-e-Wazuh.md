---
title: "Sigma e Wazuh — detecção open source"
tags: [soc, siem, sigma, wazuh, deteccao]
---

# 🛡️ Sigma e Wazuh — detecção open source

> [!abstract] Em 20 segundos
> Todo sistema registra **logs**: arquivos com o histórico do que aconteceu na máquina (quem logou, o que executou, o que falhou). Um ==SIEM== é a ferramenta que coleta e analisa esses logs procurando sinais de ataque. O ==Wazuh== é um SIEM gratuito e open source. ==Sigma== é um formato padrão para escrever regras de detecção que funcionam em vários SIEMs diferentes. É ferramenta de trabalho diário de **analista de SOC**.

```mermaid
flowchart LR
    L["🖥️ Computadores e servidores<br/>geram logs"] --> S["🚨 SIEM (Wazuh)<br/>coleta e analisa os logs"]
    R["📜 Regra Sigma (YAML)<br/>descreve o comportamento suspeito"] -->|conversor traduz| S
    S --> A["🔔 Alerta<br/>comportamento suspeito"]
```

## O que é cada um
- **Log:** registro em arquivo de tudo o que acontece num sistema — logins, programas executados, erros, conexões de rede.
- **SIEM** (Security Information and Event Management): ferramenta que coleta logs de várias máquinas, cruza os eventos e gera alertas quando encontra comportamento suspeito.
- **Wazuh:** SIEM gratuito e open source, muito usado por empresas e por quem está montando laboratório de SOC.
- **Sigma:** formato padrão (arquivo de texto em YAML) para descrever regras de detecção. Cada SIEM usa uma linguagem própria de consulta; a regra Sigma é escrita uma vez nesse formato comum e conversores geram a consulta equivalente para cada SIEM.
- **SigmaHQ:** a comunidade que mantém o formato Sigma e a maior biblioteca pública de regras de detecção: o repositório **SigmaHQ/sigma** no GitHub, com **+3.000 regras** escritas por analistas do mundo inteiro.

## Por que interessa
- Analista de SOC trabalha com essas regras todo dia. Uma regra aceita no SigmaHQ é **prova pública de experiência em detecção** — qualquer pessoa pode abrir e conferir.
- **Limite técnico real:** o Wazuh **não lê Sigma nativamente**. O valor do Sigma aqui é ser o formato comum de detecção e servir de portfólio, não "colar a regra e funcionar" direto no Wazuh.

## Estado verificado (22/12/2026)
- As etiquetas **"Good First Issue"** e **"Help Wanted"** existem no SigmaHQ/sigma, mas havia **0 issues abertas** com elas na checagem de 22/12 (idem pySigma).
- Isso não bloqueia: a porta de entrada clássica é **propor/criar uma regra nova** (issue do tipo "Rule Idea" ou PR direto), seguindo o CONTRIBUTING deles: fork → regra em YAML de uma técnica ==MITRE ATT&CK== sem cobertura → testes locais (`test_rules.py` + Sigma CLI) → Pull Request → revisão.

## Por onde estudar (fundamentos, sem pagar)
1. **Guia oficial "Getting Started" da SigmaHQ** (sigmahq.io) — gratuito, feito para quem parte do zero; o conversor roda no próprio navegador (edita a regra e vê a consulta mudar).
2. **Ler regras reais simples** no repositório (ex.: `whoami`, `vssadmin`) linha por linha — regra Sigma é curta; ler regra real ensina o padrão.
3. **TryHackMe:** existe o módulo "Detection Engineering for SOC" (salas Intro to Detection Engineering → Detection Rules Development → **Sigma Language** → SigHunt), mas é conteúdo **Premium**. Na trilha SOC Level 1, a sala Summit usa um Sigma Rule Builder simulado (contato leve).
4. Só depois: o guia de contribuição, ao montar a primeira regra.
