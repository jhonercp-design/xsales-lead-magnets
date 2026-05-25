# Cálculo de LTV Real — MRR Saudável vs Fantasma

> A planilha que separa **receita real** de **dívida disfarçada** — e mostra quanto da tua base é fantasma esperando pra sumir.

**Quem pediu:** comentou XSALES no Reel 04 da Saga Anti-Pressão ("Apertar = churn / cadê o LTV?").

**Fonte da tese:** Cliente fechado por pressão pode entrar no MRR, mas não chega no LTV. Calcular LTV usando MRR bruto inclui MRR fantasma — base inflada que vai churnar nos próximos 90 dias. LTV real é só do cliente que **passa pelo dia 90**.

---

## 1. A fórmula que separa MRR saudável de fantasma

```
LTV REAL = (MRR_saudavel × margem_bruta) / churn_real_anual

Onde:
- MRR_saudavel = MRR de clientes que passaram do dia 90
- margem_bruta = receita - custos diretos (não inclui salário founder)
- churn_real_anual = % de clientes que churnam por ano, contando só dos saudáveis
```

**A diferença que importa:**

| Métrica | MRR Bruto | MRR Saudável |
|---------|-----------|---------------|
| Inclui clientes < 90 dias | ✅ | ❌ |
| Inclui inadimplentes | ✅ | ❌ |
| Inclui clientes em downgrade pendente | ✅ | ❌ |
| Use pra: | Pitch de investidor (mas com nota de rodapé) | Decisão real de operação |

**Regra de ouro:** se você tem 30% da base com < 90 dias, **70% do seu MRR bruto pode ser fantasma**. Não tome decisões grandes (contratação, expansão) baseado em MRR bruto.

---

## 2. Planilha de cálculo de LTV Real (cole no Google Sheets)

### Aba 1 — Clientes

| Cliente | Data assinatura | Dias desde | MRR | Status | Saudável (fórmula) |
|---------|-----------------|------------|-----|--------|---------------------|
| Acme | 2026-02-15 | =TODAY()-B2 | 1997 | Ativo | =IF(AND(D2>=90, E2="Ativo"), F2*G2, 0) |
| Beta | 2026-04-20 | =TODAY()-B3 | 1997 | Ativo | =IF(AND(D3>=90, E3="Ativo"), F3*G3, 0) |
| Charlie | 2026-05-01 | =TODAY()-B4 | 1497 | Inadimplente | =IF(AND(D4>=90, E4="Ativo"), F4*G4, 0) |

**Coluna F (MRR):** valor mensal real (não o "do plano").
**Coluna G (Status):** Ativo, Inadimplente, Downgrade pendente, Cancelado.
**Coluna H (Saudável):** só conta se passou 90 dias E status é Ativo.

### Aba 2 — Métricas consolidadas

```
B1: MRR Bruto            =SUM(Clientes!F:F)
B2: MRR Saudável         =SUM(Clientes!H:H)
B3: % Saudável           =B2/B1
B4: Clientes ativos      =COUNTIF(Clientes!E:E,"Ativo")
B5: Clientes saudáveis   =COUNTIFS(Clientes!E:E,"Ativo", Clientes!D:D,">=90")
B6: % Clientes saudáveis =B5/B4

# Inputs manuais
C1: Margem bruta (%)     0.70    # ex: 70%
C2: Churn anual real (%) 0.18    # ex: 18% ao ano (só dos saudáveis)

B7: LTV REAL             =(B2*C1)/(C2/12)   # mensal × margem / churn_mensal
B8: CAC                  450     # input manual
B9: LTV:CAC              =B7/B8
```

**Leituras críticas:**
- **B3 (% saudável):** se < 70%, sua base é frágil. Foque em D+0 a D+90 antes de captar mais.
- **B9 (LTV:CAC):** < 3 = unit economics ruim. < 1 = você tá queimando caixa pra captar churn.

---

## 3. Os 4 tipos de cliente fantasma (identifique na tua base)

### Fantasma Tipo A — "Pagou mas sumiu"
- Assinou < 90 dias
- 0 logins nas últimas 2 semanas
- Provavelmente churn no D+30 ou inadimplência no D+45

**Ação:** rode [`06-dashboard-alerta-churn.md`](06-dashboard-alerta-churn.html) hoje.

### Fantasma Tipo B — "Cancelou mas o boleto ainda roda"
- Status formal Ativo
- Cliente pediu cancelamento informal (Slack, e-mail)
- Boleto vence em 5 dias

**Ação:** processo de cancelamento formal HOJE. Não deixe esfriar.

### Fantasma Tipo C — "Downgrade pendente"
- Cliente pediu pra "ver plano menor"
- Você adiou conversa
- Vai cair MRR no próximo ciclo

**Ação:** call de retenção. Entenda se é dor de uso (resolve) ou dor financeira (negocia).

### Fantasma Tipo D — "Inadimplente recorrente"
- Já 2+ boletos pagos com atraso 7+ dias
- Vai cancelar ou virar inadimplente definitivo

**Ação:** call sincera. *"Vejo que tá apertado. O que muda pra ti se a gente pausar 30 dias enquanto você organiza?"*

---

## 4. Modelo de e-mail D+60 (validar que cliente vai passar de 90 dias)

Envie pra cliente entre D+55 e D+65:

**Assunto:** Como tá o nosso D+90 — {Empresa}

> Oi {nome},
>
> Daqui a 30 dias a gente bate D+90 juntos. Esse é o marco onde:
>
> - Acumulamos dados suficientes pra otimização
> - Você toma decisão informada de continuar ou ajustar
> - A renovação anual entra em jogo
>
> Antes do D+90, quero saber 3 coisas:
>
> 1. O {AHA específico que ele nomeou no D+1} aconteceu? (Sim / parcial / não)
> 2. Qual foi o maior valor entregue até aqui?
> 3. Tem alguma frustração que ainda não te falei?
>
> Me responde 1-2 frases em cada. Se quiser, marca 30min essa semana pra revisar antes do D+90.
>
> {Assinatura}

**Por que funciona:** força avaliação consciente do cliente em momento controlado, não no D+90 quando ele já decidiu cancelar. Em 7 de 10 casos, cliente responde com sinal claro.

---

## 5. Os 3 indicadores que predizem LTV real

Monitore mensalmente:

| Indicador | Fórmula | Saudável | Risco |
|-----------|---------|----------|-------|
| **% retenção D+90** | Clientes ativos D+90 / Clientes assinados há 90+ dias | ≥ 85% | < 70% |
| **Tempo médio de churn** | Média de dias entre assinatura e cancelamento | > 365 dias | < 180 dias |
| **% expansion revenue** | Receita de upsell / MRR total | ≥ 10% | < 3% |

Os 3 juntos contam a história. Retenção alta + churn longo + expansion = SaaS saudável. Faltou um, investiga.

---

## Como você usa isso

1. **Hoje:** abra teu CRM. Conte quantos clientes têm < 90 dias. Calcula % saudável.
2. **Essa semana:** monte a planilha do §2 com tua base real. O número de LTV real provavelmente te assusta — bom, é base pra decisões reais.
3. **Próximo cliente que assinar:** já marca o e-mail D+60 no calendário. Antes do problema explodir.

> Venda forçada não é venda. É dívida disfarçada de receita. Quando a dívida vence (D+30, D+60, D+90), o MRR fantasma virou churn real. A planilha mostra quanto da tua base é fantasma esperando pra sumir.
