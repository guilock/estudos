---
title: "Bug Bounty — PortSwigger Academy & Hacker101"
tags: [bug-bounty, portswigger, hacker101, seguranca-web]
---

# 🕷️ Bug Bounty — PortSwigger Academy & Hacker101

> [!abstract] Em 20 segundos
> Treino prático de **segurança web** em laboratórios autorizados: ==PortSwigger Academy== (a escola do Burp Suite) e ==Hacker101== (CTF da HackerOne). Método: **uma classe de vulnerabilidade por vez** — teoria e labs primeiro, flags de CTF depois.

## 📊 Progresso

```
PortSwigger — total        15/279 labs
Access Control   ██████████░░░  10/13
Authentication   ████░░░░░░░░░   5/14
Hacker101        37 pontos · Postbook 4/7 flags
```

## 🗺️ Rota: Classe-Antes-da-Flag

```mermaid
flowchart LR
    F1["Fase 1<br/>PortSwigger Authentication<br/>→ flag de cookie (Postbook)"] --> F2["Fase 2<br/>Access Control (labs restantes)<br/>→ flags de deleção e post oculto"]
    F2 --> F3["Fase 3<br/>PortSwigger SQL Injection<br/>+ writeup da classe"]
    F3 --> F4["Fase 4<br/>1º programa VDP<br/>leitura de escopo primeiro"]
```

## PortSwigger Web Security Academy
- **Lições técnicas já consolidadas:**

| Lab | Técnica que ficou |
|---|---|
| Timing | Senha fixa longa + Burp Pitchfork com `X-Forwarded-For` rotativo; enumeração e brute-force na **mesma instância**; no `ffuf -fr`, escapar o `.` final (regex) |
| Bloqueio por IP | 1 login válido reseta o contador a cada 2 falhas; Pitchfork com listas pré-alinhadas |
| Bloqueio de conta | Repetir o usuário 5× revela a mensagem de bloqueio; a senha certa se distingue pelo **corpo da resposta** (todos status 200); Burp Community limita concorrência (`ffuf -t` baixo ou Turbo Intruder) |

## Hacker101 CTF (37 pontos)

| Desafio | Progresso |
|---|---|
| A little something to get you started | ✅ 1/1 |
| Micro-CMS v1 | ✅ 4/4 |
| Micro-CMS v2 | 🔄 1/3 |
| Petshop Pro | ✅ 3/3 |
| Postbook | 🔄 4/7 |

> [!warning] Regra dos writeups
> Nunca publicar valores reais de flags — só o raciocínio e a técnica.

## Programas VDP no radar (após o Hacker101)

| Programa | Plataforma | Observação |
|---|---|---|
| **Epic Games** | HackerOne | Conta de teste identificada, header de pesquisa, 1 achado por relatório |
| **Lexxen** | Próprio (Brasil) | Safe harbor, relatórios em PT |
| **Cornelsen** | Intigriti | — |

> [!important] Regras de ouro em VDP
> Somente dentro do escopo · exploração mínima · contas próprias de teste · zero divulgação antes da correção + autorização · sem DoS, brute-force contra alvos reais, spam, phishing ou engenharia social · 1 bug reproduzível por relatório.

## Ambiente de laboratório (Linux)
- **Ferramentas:** Burp Suite, nmap, ffuf, gobuster, John, GTFOBins, Wireshark, Hydra, Cisco Packet Tracer.
- **Wordlists (SecLists, `/usr/share/seclists/`):**
  - 10k: `Passwords/Common-Credentials/10k-most-common.txt`
  - 1M: `Passwords/Common-Credentials/10-million-password-list-top-1000000.txt`
  - rockyou: `Passwords/Leaked-Databases/rockyou.txt.tar.gz`
