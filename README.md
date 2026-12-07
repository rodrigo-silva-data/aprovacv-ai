# AprovaCV AI

**SaaS com IA que analisa, otimiza e formata currículos para sistemas de triagem (ATS).**
O candidato envia o currículo, recebe o diagnóstico e baixa a versão otimizada em PDF ou DOCX.

![Next.js](https://img.shields.io/badge/Next.js%2015-000000?logo=nextdotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white) ![Mercado Pago](https://img.shields.io/badge/Mercado%20Pago-Pix-00B1EA?logo=mercadopago&logoColor=white)

### 🎬 [Ver o vídeo de demonstração no LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7460779302540824577/)

> Projeto de aprendizado técnico, construído nas férias. Não é comercializado.

---

## Problema
Candidatos brasileiros enviam currículos sem saber por que são descartados (formato, palavras-chave da vaga, clareza de resultados). Ferramentas existentes são em inglês e pensadas para outro mercado.

## Solução
- Upload do currículo e extração do conteúdo
- Análise com IA (engenharia de prompts): estrutura, clareza, aderência à vaga e pontos de melhoria
- **Reformatação automática para ATS**, com geração dos arquivos em PDF e DOCX
- Pagamento via **Pix com QR Code** (Mercado Pago)
- Conta de usuário e histórico de análises

## Arquitetura

```mermaid
flowchart LR
    U[Usuário] --> FE[Next.js 15 na Vercel]
    FE --> AUTH[Supabase Auth]
    FE --> DB[(Supabase Postgres)]
    FE --> ST[Supabase Storage<br/>arquivos de CV]
    FE --> AI[API de IA<br/>análise do CV]
    FE --> MP[Mercado Pago<br/>checkout]
    MP -- webhook --> FE
```

## O que este projeto exercitou
Full stack (frontend e backend) · arquitetura SaaS · UI/UX · manipulação de PDF e DOCX · integração de pagamento · definição de MVP · estratégia de monetização e validação de produto

## Decisões de produto
| Decisão | Motivo |
|---|---|
| Mercado Pago em vez de Stripe | Pix nativo e público brasileiro |
| Supabase (Auth + DB + Storage) | Um só backend gerenciado, menos infraestrutura para manter |
| Freemium | Mostrar valor antes de cobrar |

## Métricas definidas para o MVP
- Conversão visitante → análise gratuita → análise paga
- Tempo médio de análise
- Custo de IA por análise

## Autor
Rodrigo Silva · [LinkedIn](https://www.linkedin.com/in/rodrigosilva-ops)
