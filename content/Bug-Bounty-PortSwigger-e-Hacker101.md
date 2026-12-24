---
title: "Bug Bounty — PortSwigger Academy & Hacker101"
tags: [bug-bounty, portswigger, hacker101, seguranca-web]
---

# 🕷️ Bug Bounty — PortSwigger Academy & Hacker101

## 🗺️ Rota: Classe-Antes-da-Flag
O método de estudo: para cada classe de vulnerabilidade, primeiro a teoria e os labs da classe; só depois as flags de CTF daquela classe.

```
Fase 1 — PortSwigger Authentication → flag de cookie (Postbook)
Fase 2 — PortSwigger Access Control (labs restantes) → flags de deleção e post oculto
Fase 3 — PortSwigger SQL Injection + writeup da classe
Fase 4 — Primeiro programa VDP sem recompensa (leitura de escopo primeiro)
```

## PortSwigger Web Security Academy
- **Progresso:** **15/279 labs**
  - **Access Control:** **10/13**
  - **Authentication:** **5/14**
- **Lições técnicas já consolidadas:**
  - *Lab de timing:* senha fixa longa; Burp Pitchfork com `X-Forwarded-For` rotativo (cuidado com o typo `X-Forward-For`); enumeração e brute-force precisam rodar na **mesma instância**; no `ffuf -fr`, escapar o ponto final `.` (regex).
  - *Lab de bloqueio por IP:* 1 login válido reseta o contador a cada 2 falhas; Burp Pitchfork com listas pré-alinhadas.
  - *Lab de bloqueio de conta:* repetir o usuário 5× para detectar a mensagem de bloqueio; a senha correta se distingue pelo **corpo da resposta** (nem erro genérico nem mensagem de bloqueio), todos com status 200. O Burp Community limita a concorrência (paralelismo = `ffuf -t` baixo ou Turbo Intruder).

## Hacker101 CTF (37 pontos)
- "A little something to get you started": **1/1**
- Micro-CMS v1: **4/4**
- Micro-CMS v2: **1/3** (em progresso)
- **Petshop Pro:** **3/3** (concluído)
- **Postbook:** **4/7** (em andamento)
- *Regra:* nunca publicar valores reais de flags em writeups.

## Programas VDP no radar (após o Hacker101)
1. **Epic Games** (HackerOne, programa VDP): conta de teste identificada, header de pesquisa, 1 achado por relatório.
2. **Lexxen** (Brasil, safe harbor, relatórios em PT).
3. **Cornelsen** (Intigriti).

**Regras de ouro em VDP:** somente dentro do escopo · exploração mínima · contas próprias de teste · zero divulgação antes da correção + autorização · sem DoS, brute-force contra alvos reais, spam, phishing ou engenharia social · 1 bug reproduzível por relatório.

## Ambiente de laboratório (Linux)
- Ferramentas: Burp Suite, nmap, ffuf, gobuster, John, GTFOBins, Wireshark, Hydra, Cisco Packet Tracer.
- **Wordlists (SecLists, `/usr/share/seclists/`):**
  - 10k: `Passwords/Common-Credentials/10k-most-common.txt`
  - 1M: `Passwords/Common-Credentials/10-million-password-list-top-1000000.txt`
  - rockyou: `Passwords/Leaked-Databases/rockyou.txt.tar.gz`
