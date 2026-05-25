# Lead-Magnets X Sales — Index

> Mapeamento de cada CTA "comenta XSALES" → arquivo entregável.
>
> Quando alguém comentar "Xsales" num post, este index diz **exatamente qual arquivo enviar no DM**.

**Status global:** ✅ **16 lead-magnets distintos produzidos.** Cobertura total dos 18 carrosséis de run-005 (23/05 a 28/05) + 6 reels da Saga Anti-Pressão.

---

## Mapping CTA → Arquivo

| Carrossel | Data slot | Nome do CTA na caption | Arquivo a enviar | Status |
|-----------|-----------|------------------------|------------------|--------|
| carr-07 | 23/05 08:08 ✅ | Script de Cravamento de Próximo Passo | `01-script-cravamento-proximo-passo.md` | ✅ pronto |
| carr-08 | 23/05 12:34 ✅ | Kit Desarme de Timing | `02-kit-desarme-timing.md` | ✅ pronto |
| carr-09 | 23/05 19:19 🔥 | Plano de Aha em 7 Dias | `03-plano-aha-7-dias.md` | ✅ pronto |
| carr-10 | 24/05 08:08 | Template de MAP B2B | `04-template-map-b2b.md` | ✅ pronto |
| carr-11 | 24/05 12:34 | Script Anti-Comparativo | `05-script-anti-comparativo.md` | ✅ pronto |
| carr-12 | 24/05 19:19 | Dashboard de Alerta de Churn | `06-dashboard-alerta-churn.md` | ✅ pronto |
| carr-13 | 25/05 08:08 | Mapa do Comitê Comprador B2B | `07-mapa-comite-comprador.md` | ✅ pronto |
| carr-14 | 25/05 12:34 | Roteiro Quebra-Timing | reusa `02-kit-desarme-timing.md` | ✅ pronto (reuso) |
| carr-15 | 25/05 19:19 | Plano de Aha em 7 Dias (v2) | reusa `03-plano-aha-7-dias.md` | ✅ pronto (reuso) |
| carr-16 | 26/05 08:08 | Mapa de Pricing Conversation Anti-Surpresa | `08-mapa-pricing-conversation.md` | ✅ pronto |
| carr-17 | 26/05 12:34 | Script Concorrente Barato | reusa `05-script-anti-comparativo.md` | ✅ pronto (reuso) |
| carr-18 | 26/05 19:19 | Protocolo Handoff Vendas-CS | `09-protocolo-handoff-vendas-cs.md` | ✅ pronto |
| carr-19 | 27/05 08:08 | Atlas de Procrastinação B2B | reusa `02-kit-desarme-timing.md` | ✅ pronto (reuso) |
| carr-20 | 27/05 12:34 | Manual Anti-Adiamento Q+1 | reusa `02-kit-desarme-timing.md` | ✅ pronto (reuso) |
| carr-21 | 27/05 19:19 | Roteiro Time-to-Value 7 Dias | reusa `03-plano-aha-7-dias.md` | ✅ pronto (reuso) |
| carr-22 | 28/05 08:08 | Checklist Próximo Passo Cravado | reusa `01-script-cravamento-proximo-passo.md` | ✅ pronto (reuso) |
| carr-23 | 28/05 12:34 | Painel Visão vs Preço | reusa `05-script-anti-comparativo.md` | ✅ pronto (reuso) |
| carr-24 | 28/05 19:19 | Mapa de Sucessão de Campeão | `10-mapa-sucessao-campeao.md` | ✅ pronto |
| **reel-01** | 23/05 15:16 | Método de Negociação Estruturada | `11-metodo-negociacao-estruturada.md` | ✅ pronto |
| **reel-02** | 23/05 22:23 | Checklist de Maturidade de Valor | `12-checklist-maturidade-valor.md` | ✅ pronto |
| **reel-03** | 24/05 15:16 | Diagnóstico de Funil — Onde Está o Empurrão | `13-diagnostico-funil-empurrao.md` | ✅ pronto |
| **reel-04** | 24/05 22:23 | Cálculo de LTV Real | `14-calculo-ltv-real.md` | ✅ pronto |
| **reel-05** | 25/05 15:16 | Roteiro de Call de Qualificação | `15-roteiro-call-qualificacao.md` | ✅ pronto |
| **reel-06** | 25/05 22:23 | Framework de Consciência de Valor | `16-framework-consciencia-valor.md` | ✅ pronto |

---

## Como entregar no DM (até auto-DM estar pronto)

**Por enquanto, manual.** Quando alguém comentar "Xsales" num carrossel:

1. Abre este INDEX.md
2. Identifica o carrossel pelo conteúdo do post
3. Abre o arquivo correspondente
4. Copia o conteúdo (ou exporta como PDF) e envia no DM
5. Tom do DM:
   > "Eaí {nome}, obrigado pelo comenta. Aqui vai o {nome do material} prometido. Qualquer dúvida me chama por aqui mesmo. 🤝"

---

## Gap aberto — auto-DM via Graph API

A memória [project_xsales_caption_cta](C:\Users\Jhone\.claude\projects\c--Users-Jhone-OneDrive--rea-de-Trabalho-X-Sales\memory\project_xsales_caption_cta.md) define que toda caption tem CTA "Xsales" e auto-DM/reply deve ser **código nosso via Graph API**, não ManyChat.

**Atualmente isso ainda não foi construído.** Risco: se um post pega tração e dezenas de pessoas comentarem "Xsales", você vai responder manualmente. Em volume, isso degrada — pessoas esperam DM em < 5min e desistem.

**Próximo grande projeto operacional sugerido:** webhook Graph API → identifica comment "Xsales" → mapeia carrossel → envia DM com lead-magnet correto. Existe esqueleto disso em algum lugar do projeto? Memo [project_xsales_automation_path](C:\Users\Jhone\.claude\projects\c--Users-Jhone-OneDrive--rea-de-Trabalho-X-Sales\memory\project_xsales_automation_path.md) confirma decisão por Meta Graph API oficial — mas não vi código implementado.
