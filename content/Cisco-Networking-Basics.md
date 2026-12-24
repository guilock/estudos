---
title: "Cisco Networking Basics — redes do zero ao Packet Tracer"
tags: [redes, cisco, networking-basics, packet-tracer]
---

# 🌐 Cisco Networking Basics — redes

> [!abstract] Em 20 segundos
> Curso **Networking Basics** da ==Cisco Networking Academy==: fundamentos de redes de computadores — como os dispositivos se conectam, como os dados trafegam (==TCP/IP==), endereçamento ==IPv4 e IPv6==, protocolos e configuração prática no simulador **Packet Tracer**. **Concluído em dez/2026**, com certificado e badge público verificável.

> [!success] Credencial verificável
> **Networking Basics — Cisco Networking Academy** · concluído em **23/12/2026** · Exame final **76/100** · média do curso **82%** · [Badge público no Credly](https://www.credly.com/badges/828bd638-7892-4e87-a39b-2788e592cc19)

## 🗺️ O caminho do curso

```mermaid
flowchart LR
    A["Fundamentos<br/>componentes e tipos de rede"] --> B["Endereçamento<br/>IPv4 · IPv6 · subnetting"]
    B --> C["Protocolos e serviços<br/>DHCP · DNS · HTTP · FTP · e-mail"]
    C --> D["Prática no Packet Tracer<br/>montar, configurar e diagnosticar"]
```

## O que foi estudado
- **Fundamentos:** o que é uma rede, componentes (hosts, switches, roteadores), tipos de rede (LAN, WAN, WLAN), modelos OSI e TCP/IP.
- **Endereçamento IP:** IPv4 e IPv6, máscara de rede, **subnetting** (dividir uma rede em sub-redes), gateway, DHCP e DNS.
- **Comutação e roteamento:** como switches encaminham quadros pela tabela MAC e como roteadores escolhem rotas entre redes.
- **Protocolos e serviços:** HTTP/HTTPS, FTP, e-mail (SMTP/POP3/IMAP), Telnet × SSH, ping, traceroute e ARP na prática.
- **Segurança básica e diagnóstico:** senhas e acesso seguro a equipamentos, leitura de sintomas e isolamento de falhas por camada.

## Laboratórios práticos (Packet Tracer)

| Lab | O que foi feito | O que ficou de aprendizado |
|---|---|---|
| 04 — ARP e subnetting | Observar o ARP montando a tabela MAC/IP e praticar divisão de sub-redes | ARP liga IP a MAC dentro da rede local; subnetting define quantos hosts cabem em cada sub-rede |
| 05 — Montando uma LAN | Ligar PCs, switch, roteador e impressora numa rede local funcional | Se o roteador está desligado, os PCs caem em endereço APIPA (169.254.x.x) — sintoma clássico de "sem DHCP" |
| 06 — FTP, Telnet e SSH | Subir serviço FTP e testar acessos remotos a um roteador | FTP usa as portas 21 (controle) e 20 (dados) e vai sem criptografia; Telnet idem — por isso o acesso seguro é SSH |
| 07 — Ping e diagnóstico | Testar conectividade ponta a ponta com ping e interpretar as respostas | Ping confirma alcance; o tipo de erro (timeout × destino inalcançável) aponta onde está a falha |

> [!note] Código e registros
> Os arquivos dos laboratórios (`.pka`, imagens e anotações) estão no repositório [network-labs](https://github.com/Guilock/network-labs) do GitHub.
