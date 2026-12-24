# Guilherme — Estudos

Site estático feito com [Quartz v5](https://quartz.jzhao.xyz/) e publicado via GitHub Pages.

- **Site público:** https://guilock.github.io/estudos
- **Conteúdo:** notas, resumos e roteiros de estudo de redes, segurança da informação e faculdade.

## Como o conteúdo entra

Este repositório não é espelho direto do vault pessoal. Só entram arquivos revisados e limpos em `content/`.

## Build local

```bash
npm ci
npx quartz plugin install
npx quartz build
```

Para visualizar localmente:

```bash
npx quartz build --serve
```
