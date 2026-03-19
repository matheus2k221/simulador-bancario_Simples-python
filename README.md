
# 🏦 Banco Mister

> *"Aqui seu dinheiro some em um passe de mágica"*

Banco Mister é um banco digital fictício construído com **Streamlit**, desenvolvido como projeto educacional para simular operações bancárias reais em uma interface web elegante com tema dark/gold.

---

## 📋 Funcionalidades

- **Cadastro e Login** — criação de conta com validação de nome, idade mínima (18 anos), e-mail, telefone e senha
- **Conta Corrente** — saldo + limite de crédito fixo de R$ 500,00
- **Conta Poupança** — rendimento manual de 5% sobre o saldo
- **Depósito** — adição de valores a qualquer conta
- **Saque** — retirada com controle de limite (corrente) ou saldo (poupança)
- **Transferência** — entre contas de usuários diferentes dentro do sistema
- **PIX** — envio por chave (e-mail, telefone ou número de conta); recebimento com chaves cadastradas automaticamente
- **Extrato** — histórico completo de transações por conta, com cores diferenciando créditos e débitos

---

## 🗂️ Estrutura do Código

```
banco_mister.py
│
├── CSS Global               # Tema dark com gradientes dourados, fontes Playfair Display / DM Sans / DM Mono
│
├── Classes de Domínio
│   ├── ContaBancaria        # Classe base: saldo, histórico, depósito
│   ├── ContaCorrente        # Herda ContaBancaria: saque com limite de R$ 500
│   ├── ContaPoupanca        # Herda ContaBancaria: saque simples + método render() (juros 5%)
│   └── Usuario              # Dados do cliente: nome, nascimento, telefone, e-mail, usuário, senha, CPF fake
│
├── Session State (_init)    # Gerencia estado global: usuários, banco, sessão, mensagens flash
│
├── Utilitários
│   ├── gerar_numero_conta() # Sequencial + dígito aleatório (ex: 0001-47)
│   ├── gerar_cpf_fake()     # Identificador interno (ex: USR384921)
│   ├── validar_telefone()   # Aceita 10 ou 11 dígitos
│   ├── validar_email()      # Regex padrão
│   └── calcular_idade()     # Baseado na data de nascimento
│
├── Componentes Visuais
│   ├── card_conta_html()    # Card HTML com badge de tipo, saldo colorido e limite
│   ├── show_flash()         # Mensagens de feedback (sucesso/erro/info/aviso)
│   └── render_sidebar()     # Menu lateral com dados do usuário logado
│
├── Páginas
│   ├── page_login()         # Tela de login
│   ├── page_cadastro()      # Formulário de cadastro com validações
│   ├── page_home()          # Dashboard com resumo das contas
│   ├── page_minhas_contas() # Listagem de contas do usuário
│   ├── page_abrir_conta()   # Abertura de nova conta (Corrente ou Poupança)
│   ├── page_deposito()      # Formulário de depósito
│   ├── page_saque()         # Formulário de saque
│   ├── page_transferencia() # Transferência entre contas
│   ├── page_pix()           # Envio e recebimento via PIX
│   └── page_extrato()       # Histórico de transações
│
└── Router                   # Controla qual página exibir via st.session_state.pagina
```

---

## ⚙️ Requisitos

- Python 3.9+
- Streamlit

Instale a dependência com:

```bash
pip install streamlit
```

---

## ▶️ Como Executar

```bash
streamlit run banco_mister.py
```

Acesse no navegador: `http://localhost:8501`

---

## 🔐 Regras de Negócio

| Regra | Detalhe |
|---|---|
| Idade mínima | 18 anos para cadastro |
| Limite da Conta Corrente | R$ 500,00 (fixo) |
| Rendimento da Poupança | 5% sobre o saldo (aplicado manualmente) |
| Chaves PIX automáticas | E-mail, telefone e número(s) de conta |
| Senha mínima | 6 caracteres |
| Username | Sem espaços, único por sistema |

---

## 💡 Observações

- Os dados são armazenados **apenas em memória** (`st.session_state`). Ao reiniciar o app, todos os cadastros e saldos são perdidos.
- O CPF usado internamente é fictício (`USR######`), gerado automaticamente para identificar o titular sem coletar dados reais.
- O projeto é **educacional** e não está conectado a nenhum sistema financeiro real.

---

## 🎨 Design

Interface com tema escuro inspirado em bancos digitais premium:

- Paleta: fundo `#07070f` com detalhes dourados (`#d4af37`)
- Tipografia: **Playfair Display** (títulos), **DM Sans** (texto), **DM Mono** (valores e códigos)
- Componentes customizados via HTML/CSS injetado no Streamlit
