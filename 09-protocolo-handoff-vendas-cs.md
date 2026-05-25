# Protocolo Handoff Vendas-CS

> Os 30 dias que decidem se o cliente que você acabou de fechar vai ficar 24 meses ou cancelar no D+42.

**Quem pediu:** comentou XSALES no carrossel sobre handoff vendas-CS / churn primeiros 90 dias (carr-18).

**Fonte da tese:** **67%** do churn em SaaS acontece nos primeiros 90 dias (Userlens.io). **75%** dos novos usuários somem na primeira semana (Shno.co, 2026). Handoff estruturado corta churn dos primeiros 90 dias em **30-40%** (Vitally.io). Founder solo confunde "vendi" com "entreguei".

---

## 1. Cronograma D+0 a D+30 — o ritual fixo

| Dia | Marco | Duração | Quem conduz | Entregável |
|-----|-------|---------|-------------|------------|
| **D+0** | Contrato assinado | - | Vendedor | Acesso liberado em até 4h. Não e-mail automático: humano. |
| **D+1** | **Kickoff** | 30min | Vendedor + CS + cliente | Repete promessa. Define 3 marcos. Agenda 4 checks. |
| **D+3** | Check de configuração | 15min | CS | Cliente já completou setup mínimo + 1 ação significativa? |
| **D+7** | **AHA confirmation** | 30min | CS + cliente | O AHA prometido aconteceu? Cliente reconhece em voz alta. |
| **D+14** | Check de adoção | 15min | CS | 2º usuário adicionado? Uso semanal estabilizado? |
| **D+21** | Check de expansão | 15min | CS | Quais features ainda não usadas? Próximo módulo? |
| **D+30** | **Renovação antecipada** | 45min | CS + champion | NRR check. "Viu? Não viu? Falta?" Decisão de continuidade. |

**Regra de ouro:** todos os checks **agendados no contrato**. Não é "se precisar". É "tô marcado".

---

## 2. Modelo de e-mail de KICKOFF (D+1)

**Quando:** até 24h após contrato assinado.

**Assunto:** Bem-vindo {Empresa} — vamos garantir teu D+7

> Oi {nome},
>
> Antes do ritual genérico, 3 coisas:
>
> **1. O que combinamos:**
> Na call do dia {data}, você falou que em 7 dias queria ver {AHA específico que ele nomeou}. Esse é o nosso marco do D+7. Não vou esquecer.
>
> **2. Os 3 marcos das próximas 4 semanas:**
> - **D+7:** {AHA cliente nomeou na call de vendas}
> - **D+14:** {2 usuários ativos, integração X rodando}
> - **D+30:** {primeiro resultado mensurável — ex: pipeline subir 20%}
>
> **3. Os 4 checks no teu calendário (manda aceite agora):**
> - D+3 ({data}, {hora}) — 15min, configuração
> - D+7 ({data}, {hora}) — 30min, AHA review
> - D+14 ({data}, {hora}) — 15min, adoção
> - D+30 ({data}, {hora}) — 45min, NRR review
>
> Se faltar em 2, eu ligo. Acordo?
>
> {Assinatura}

**Anexo:** 1 página com fluxo dos primeiros 7 dias (setup → primeira ação → AHA esperado).

---

## 3. Pautas exatas de cada check

### Pauta D+3 (15min)

```
[2min] Setup completo? Sim / parcial / não-começou?
[3min] Demonstra ação principal (compartilhamento de tela)
[3min] Lista 1-3 dúvidas que travaram
[5min] Próximas 4 ações até D+7 (specific)
[2min] Bloqueios? Algo do nosso lado?
```

### Pauta D+7 (30min)

```
[2min] AHA aconteceu? Sim / não / parcial
[10min] Se SIM → reconhecimento em voz alta + screenshot do resultado
        Se NÃO → diagnóstico honesto: produto, processo ou prioridade?
        Se PARCIAL → o que falta + replanejamento D+14
[10min] Próximo objetivo (D+14)
[5min] Quem mais do time precisa entrar?
[3min] Bloqueios + ação imediata pós-call
```

### Pauta D+14 (15min)

```
[3min] Métricas: login, ações, usuários
[5min] Adoção interna (quem usa, frequência, qualidade)
[5min] Próxima feature/módulo a destravar
[2min] Risco visível?
```

### Pauta D+30 (45min) — **RENOVAÇÃO ANTECIPADA**

```
[5min] Métricas dos 30 dias (objetivo: cliente apresenta os números)
[15min] "O que viu, o que não viu, o que falta?"
[10min] Plano dos próximos 60 dias (objetivo, marcos, owner)
[5min] NPS conversacional: "Recomendaria? Pra quem? Com que ressalva?"
[10min] Compromisso de continuidade (formal ou informal)
```

---

## 4. Planilha de Leading Indicators (login length, módulo completo, pergunta aberta)

| Indicador | O que mede | Sinal saudável | Sinal de risco | Ação |
|-----------|------------|----------------|----------------|------|
| **Login length** | Duração média da sessão | ≥ 12min | < 5min ou cliente apenas "passa o olho" | Liga, descobre obstáculo |
| **Módulo completo** | % do produto explorado nos primeiros 7d | ≥ 60% das ações core | < 30% até D+7 | Tutorial guiado D+7 |
| **Perguntas abertas** | Volume de dúvidas trazidas pelo cliente | 2-5/semana | 0/semana até D+14 | Cliente desistiu ou tá usando casca |
| **Usuários adicionados** | Expansão interna do time | ≥ 2º usuário até D+14 | 1 usuário até D+21 | Sessão de team enablement |
| **Pergunta de continuidade** | Comportamento pre-renovação | Pede roadmap, novas features | Reduz uso silenciosamente | Conversa formal D+45 |

**Como rodar:** segunda-feira 9h, 10min pra checar a planilha pra cada cliente em D+1 a D+45. Identifica os de risco. Liga **hoje**, não no D+30.

---

## 5. Script de ligação D+7 (se cliente não compareceu ao check)

**Quando:** D+7 16h se ele não confirmou o check do D+7.

> "Eaí {nome}, {seu nome} aqui — tô te ligando porque combinamos o check do D+7 hoje. Tu sumiu da call. Quero entender 1 coisa rápida:
>
> O {AHA que ele nomeou} aconteceu, parcialmente aconteceu ou tá longe?
>
> {pausa 5s pra resposta dele}
>
> Se aconteceu: parabéns, reagenda 15min essa semana pra próxima fase.
> Se parcialmente: a gente faz o check agora mesmo, 10min, e replaneja D+14.
> Se longe: tu prefere que eu volte na quarta com um plano novo ou prefere conversar agora?"

**Por que funciona:**
- Liga, não WhatsApp. Sinal de seriedade.
- Sem cobrança — pergunta sobre AHA, não sobre presença na call.
- 3 saídas claras, todas com próxima ação concreta.

Em 8 de 10 casos, cliente que sumiu do check D+7 não tinha AHA. Você reverte agora ou aceita o churn no D+30.

---

## 6. O que NUNCA fazer (anti-padrões)

| Anti-padrão | Por que mata o cliente |
|-------------|-------------------------|
| E-mail automático "bem-vindo" como kickoff | Cliente entende que ninguém está olhando. |
| "Qualquer coisa me chama" | Cliente não fala. Cliente abandona. |
| Mandar PDF de 40 páginas no D+1 | Ele não vai ler. Vai sentir-se sobrecarregado. |
| Passar o cliente pro CS sem reunião conjunta no D+1 | CS herda história zero. Cliente repete dor. Atrito vira fricção. |
| Pular o check D+30 ("tudo bem, ele tá ativo") | NRR é construído no D+30, não no D+90. |

---

## Como você usa isso

1. **Próximo cliente que assinar:** aplica o cronograma D+0 a D+30 **literalmente**. Manda o e-mail de kickoff em até 24h.
2. **Base atual:** olha quais clientes estão entre D+1 e D+30. Retroativamente cria o cronograma e agenda o próximo check. Não dá pra fazer todos — faz os 5 de maior MRR.
3. **Próxima discovery:** já mencione "depois que fechar, você vai ter 4 checks marcados". Sinaliza profissionalismo e reduz medo de "comprei e fui abandonado".

> Fechar é dopamina. Entregar é trabalho. Cliente novo de SaaS é frágil. Não precisa de heroísmo. Precisa de presença marcada no calendário.
