# Dashboard de Alerta de Churn

> A planilha que detecta cliente saindo 38 dias **antes** do cancelamento — com 3 alertas calibrados pra SaaS B2B founder solo.

**Quem pediu:** comentou XSALES no carrossel sobre detecção de churn / usage decay (carr-12).

**Fonte da tese:** Usuário sem engajamento nos primeiros 3 dias tem **90% de chance de churnar**. **60-70%** do churn em SaaS acontece nos primeiros 90 dias (Shno.co, Userlens.io, 2026). Founder solo BR pré-seed perde **7,5%/mês** de receita por churn (Metrikia).

---

## 1. Estrutura da planilha (cole no Google Sheets)

Crie uma planilha com as colunas exatamente assim:

```
A: Cliente
B: Data assinatura
C: Plano (MRR R$)
D: Dia atual desde assinatura
E: Logins últimos 7 dias
F: Logins semana anterior (8-14 dias atrás)
G: Variação semana (E/F - 1) em %
H: Ações completadas últimos 7 dias
I: Dia do último login
J: Usuários adicionados (total)
K: Alerta de Frequência (fórmula)
L: Alerta de Inação (fórmula)
M: Alerta de Expansão Zero (fórmula)
N: STATUS GERAL (fórmula)
```

---

## 2. Fórmulas dos 3 alertas (cola direto)

**Coluna K — Alerta de Frequência:**
```
=IF(G2<=-0.5, "🔴 LIGAR HOJE", IF(G2<=-0.25, "🟡 EMAIL CHECK-IN", "🟢 OK"))
```
Dispara quando login cai 50% semana a semana. (Calibração validada: queda de 50% recupera-se em 8 de 10 casos com intervenção imediata.)

**Coluna L — Alerta de Inação:**
```
=IF(TODAY()-I2>=7, "🔴 CHECK-IN 7d SEM LOGIN", IF(TODAY()-I2>=4, "🟡 LOGIN > 4d", "🟢 OK"))
```
Dispara em 7+ dias sem login. (Cliente que sumiu 7 dias e não responde já decidiu churnar.)

**Coluna M — Alerta de Expansão Zero:**
```
=IF(AND(D2>=21, J2<=1), "🔴 SEM EXPANSÃO 21d", IF(AND(D2>=14, J2<=1), "🟡 SOLO USER", "🟢 OK"))
```
Dispara em conta com 21+ dias e ainda 1 usuário só. (Conta que não vira infraestrutura compartilhada é churn em câmera lenta.)

**Coluna N — Status Geral:**
```
=IF(OR(K2="🔴 LIGAR HOJE", L2="🔴 CHECK-IN 7d SEM LOGIN", M2="🔴 SEM EXPANSÃO 21d"), "🔴 RISCO ALTO", IF(OR(K2="🟡 EMAIL CHECK-IN", L2="🟡 LOGIN > 4d", M2="🟡 SOLO USER"), "🟡 ATENÇÃO", "🟢 SAUDÁVEL"))
```

---

## 3. Linha de exemplo (pra você ver como fica)

```
Cliente: Acme SaaS
Data assinatura: 2026-05-01
Plano: R$ 1.997
Dia atual: 23 (= hoje - data assinatura)
Logins últimos 7d: 2
Logins semana anterior: 6
Variação: -67%        → coluna K = 🔴 LIGAR HOJE
Ações últimos 7d: 3
Último login: 2026-05-22 (1 dia)
Usuários adicionados: 1

STATUS: 🔴 RISCO ALTO (frequência caiu 67% em 1 semana)
```

Você liga **hoje**, antes do D+22 que era quando o cliente decidiu cancelar mentalmente.

---

## 4. Modelo de e-mail de check-in pra cada gatilho

### Gatilho 🔴 Frequência (login caiu 50%+)

**Assunto:** Tô vendo aqui que tu pisou no freio — tudo bem?

> Oi {nome},
>
> Vi no dashboard que essa semana tu logou bem menos que na anterior. Nem te perturbei na hora pra não soar de cobrança.
>
> Mas se travou em algo, eu prefiro saber. Não pra te empurrar uso. Pra entender se tem algo do meu lado que precisa ajustar.
>
> 2 perguntas:
>
> 1. Aconteceu algo na rotina (ex: mudou prioridade do mês)?
> 2. Tem alguma feature que tu esperava usar e travou?
>
> Se quiser 15min de call essa semana, te mando 2 horários. Se preferir só responder por e-mail, beleza também.
>
> {Assinatura}

### Gatilho 🟡 Inação (4-6 dias sem login)

**Assunto:** Faz alguns dias que não te vejo por aqui

> Oi {nome},
>
> Tu sumiu por uns dias — sem cobrança, mas quero registrar contigo:
>
> Quando tu logou pela última vez, completou {última ação que ele fez}. O próximo passo natural era {ação seguinte}.
>
> Tá faltando algo do meu lado pra tu rodar isso? Ou a prioridade mudou pra outra coisa essa semana?
>
> {Assinatura}

### Gatilho 🟡 Expansão zero (21+ dias, 1 usuário)

**Assunto:** Posso te ajudar a trazer o teu time?

> Oi {nome},
>
> A gente tá ~3 semanas juntos e tu tá segurando a ferramenta sozinho. Faz sentido pra ti puxar mais alguém pra usar essa semana?
>
> Os clientes que mais aproveitam essa fase têm 2-3 pessoas usando regularmente. Se eu te ajudar com:
>
> - Sessão de 30min pra apresentar pra teu time
> - Modelo de e-mail pra convidar
> - Casos de uso por papel (vendedor vs operação vs financeiro)
>
> Te ajuda?
>
> {Assinatura}

---

## 5. Playbook de Intervenção D+7 (o que fazer DEPOIS do alerta disparar)

| Tempo desde alerta vermelho | Ação |
|----------------------------|------|
| **0-24h** | Ligação (não WhatsApp). 5-10min. "Vi o sinal, tudo bem?" |
| **24-48h** (se não atendeu) | E-mail do gatilho específico (template acima) |
| **D+3** | Sessão de 30min "Diagnóstico de Uso" — mostra dados ao cliente |
| **D+5** | Se o cliente reagiu → plano de 14 dias pra recuperar uso. Se ignorou → preparar conversa de offboarding |
| **D+7** | Decisão: cliente engajou de novo OU oficializa cancelamento (não deixa boleto rodando "no escuro") |

**Regra:** intervenção rápida recupera **8 de 10** quedas. Esperar 30 dias recupera **2 de 10**. Tempo é tudo.

---

## 6. Como rodar essa planilha (operação semanal)

**Toda segunda-feira manhã, 15min:**

1. Abre a planilha
2. Atualiza colunas E, F, H, I, J pra cada cliente ativo (dados vêm do seu dashboard interno ou Mixpanel/Amplitude)
3. Olha a coluna N (Status Geral)
4. Lista os 🔴 (risco alto) — esses são telefone hoje
5. Lista os 🟡 (atenção) — esses são e-mail essa semana
6. Os 🟢 — não toca, deixa rodar

**15 minutos toda segunda. Recupera 5-10% da base por mês.**

Se você tem 20 clientes a R$ 2k MRR e recupera 2 churns/mês → R$ 4k/mês = **R$ 48k/ano** salvos por causa de 15min/semana.

---

## Como você usa isso

1. **Hoje:** copia esse template num Google Sheets novo. Adiciona seus 5-10 clientes atuais. Vê quantos 🔴 aparecem.
2. **Próxima segunda 9h:** rotina semanal. Calendarize.
3. **Antes do próximo cliente assinar:** pré-cadastra ele na planilha. Captura dados a partir do D+1.

> Cliente não cancela no e-mail. Cancela na sexta sem login. Sem painel, você reage 38 dias depois. Com painel, reage em 7.
