# 👻 Ghost-Founder Squad — Guia de Uso Completo

> Um time de 3 agentes IA que roda seu negócio no piloto automático.

---

## 🚀 Instalação

### Pré-requisitos
- AIOS instalado (`aios --version`)
- Node.js instalado
- API Key configurada (OpenAI, Anthropic ou Gemini)

### Instalar o Squad
```bash
npx squads add 48cork/ghost-founder -y
```

---

## 🤖 Os 3 Agentes

| Agente | Função | Quando usar |
|--------|--------|-------------|
| 🎯 Lead Gen Agent | Prospecta e qualifica leads | Quando precisar de novos clientes |
| 📊 CRM Agent | Organiza e acompanha o pipeline | Para gerenciar relacionamentos |
| 💰 Invoicing Agent | Gera e envia cobranças | Quando fechar um contrato |

---

## 📋 Passo a Passo de Uso

### PASSO 1 — Prospectar Leads (Lead Gen Agent)

Após instalar, acesse o agente no AIOS e envie comandos como:

```
"Encontra 10 freelancers ou pequenas agências que mencionaram 
estar sobrecarregados com tarefas manuais"
```

```
"Busca empresas com 1 a 10 funcionários que precisam de 
automação de processos"
```

**O agente vai retornar:**
```
LEAD NAME: Maria Silva
COMPANY: Studio MS Design
CONTACT: maria@studioms.com
PAIN POINT: Gasta 3h/dia enviando propostas manualmente
OUTREACH MESSAGE: Olá Maria, vi que você mencionou...
```

---

### PASSO 2 — Organizar no CRM (CRM Agent)

Após receber os leads, passe para o CRM Agent:

```
"Adiciona Maria Silva da Studio MS Design como novo lead, 
contato feito hoje, dor: envia propostas manualmente, 
próxima ação: enviar proposta amanhã"
```

**Estágios do pipeline:**
- 🔵 **New** — Lead identificado
- 📧 **Contacted** — Primeiro contato feito
- 🤝 **Negotiating** — Em negociação
- ✅ **Closed** — Contrato fechado
- ❌ **Lost** — Perdeu o interesse

**Comandos úteis:**
```
"Mostra o resumo do meu pipeline hoje"
"Quais leads não foram contatados há mais de 3 dias?"
"Move Maria Silva para o estágio Negotiating"
```

---

### PASSO 3 — Faturar (Invoicing Agent)

Quando um cliente fechar contrato:

```
"Maria Silva fechou contrato de R$2.500 para criação de 
identidade visual, gera a fatura com vencimento em 7 dias"
```

**O agente vai gerar:**
```
INVOICE NUMBER: INV-001
CLIENT: Maria Silva — Studio MS Design
SERVICE: Criação de Identidade Visual
VALUE: R$ 2.500,00
ISSUE DATE: 25/02/2026
DUE DATE: 04/03/2026
STATUS: Enviada
```

**Acompanhamento automático:**
```
"Verifica quais faturas estão pendentes"
"Envia lembrete para clientes com fatura vencida"
```

---

## 🔄 Workflow Completo (Dia a Dia)

```
MANHÃ
├── Lead Gen Agent → "Encontra 5 novos leads hoje"
├── CRM Agent → "Mostra o resumo do pipeline"
└── CRM Agent → "Quem precisa de follow-up hoje?"

TARDE  
├── CRM Agent → "Atualiza status dos leads contatados"
└── Invoicing Agent → "Verifica faturas pendentes"

NOITE
└── CRM Agent → "Gera relatório do dia"
```

---

## 💡 Dicas de Uso

**Para melhores resultados:**
- Seja específico nos comandos — quanto mais detalhes, melhor o resultado
- Mantenha o CRM atualizado diariamente
- Use o Lead Gen Agent 3x por semana para manter o pipeline cheio
- Configure o Invoicing Agent para follow-up automático em 5 dias

**Exemplo de rotina semanal:**
- Segunda: Prospectar 20 novos leads
- Terça/Quarta: Entrar em contato e atualizar CRM
- Quinta: Follow-up com leads em negociação
- Sexta: Fechar contratos e emitir faturas

---

## ❓ Suporte

Dúvidas ou sugestões? Abra uma issue no repositório:
👉 https://github.com/48cork/ghost-founder

---

*Ghost-Founder Squad v1.0.0 — by 48cork*
