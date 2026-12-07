# AprovaCV AI

**SaaS de análise de currículo com IA para o mercado brasileiro.**
O candidato envia o currículo, recebe diagnóstico e sugestões de melhoria, e desbloqueia a análise completa via pagamento.

`Next.js 15` `Supabase` `Mercado Pago` `Vercel`

---

## Problema
Candidatos brasileiros enviam currículos sem saber por que são descartados (formato, palavras-chave da vaga, clareza de resultados). Ferramentas existentes são em inglês e pensadas para outro mercado.

## Solução
- Upload do currículo e leitura do conteúdo
- Análise com IA: estrutura, clareza, aderência à vaga, pontos de melhoria
- Plano gratuito + análise completa paga via Mercado Pago (Pix e cartão)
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

## Decisões de produto
| Decisão | Motivo |
|---|---|
| Mercado Pago em vez de Stripe | Pix nativo e público brasileiro |
| Supabase (Auth + DB + Storage) | Um só backend gerenciado, menos infraestrutura para manter |
| Freemium | Mostrar valor antes de cobrar |

## Métricas acompanhadas
- Conversão visitante → análise gratuita → análise paga
- Tempo médio de análise
- Custo de IA por análise

## Autor
Rodrigo Silva · [LinkedIn](https://www.linkedin.com/in/rodrigosilva-ops)
