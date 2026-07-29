# 💰 Gerenciador Financeiro Pessoal com n8n

Automação para controle financeiro pessoal desenvolvida no **n8n**, integrando **Telegram** e **Google Sheets** para registro rápido de despesas e receitas em tempo real.

---

## 🎯 O Problema
Registrar gastos diários em planilhas ou aplicativos tradicionais costuma ser burocrático, levando à desistência do acompanhamento financeiro por falta de praticidade no dia a dia.

## 🚀 A Solução
Um fluxo automatizado que permite enviar mensagens rápidas de texto ou áudio via Telegram para registrar transações automaticamente em uma planilha estruturada do Google Sheets, mantendo o controle atualizado sem esforço.

---

## 🛠️ Tecnologias Utilizadas
* **n8n:** Orquestração da automação e lógica de negócios.
* **Telegram Bot API:** Interface amigável de entrada de dados via chat.
* **Google Sheets API:** Armazenamento e categorização dos registros financeiros.

---

## 📌 Como Replicar este Projeto

### Pré-requisitos
1. Uma instância do **n8n** (Cloud ou Self-hosted).
2. Um Bot criado no Telegram via **BotFather** (para obter o Token).
3. Uma conta Google com acesso ao Google Sheets.

### Passo a Passo
1. Faça o download do arquivo `gerenciador-financeiro-pessoal` disponível neste repositório.
2. No seu n8n, clique em **Workflows > Import from File** e selecione o arquivo baixado.
3. Configure as credenciais das conexões:
   * **Telegram API:** Insira seu Bot Token.
   * **Google Sheets OAuth2:** Conecte sua conta Google e selecione a sua planilha financeira.
4. Ative o workflow (`Active = True`).
