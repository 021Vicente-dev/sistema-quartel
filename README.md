# 🔰 Cantina Militar - Sistema de Gestão de Vendas & Cobrança Automatizada

<p align="center">
  <img src="https://shields.io" alt="React" />
  <img src="https://shields.io" alt="Vite" />
  <img src="https://shields.io" alt="Supabase" />
  <img src="https://shields.io" alt="Vercel" />
</p>

## 📝 Sobre o Projeto

Este é um sistema **Full Stack** real desenvolvido para solucionar um problema de gestão interna na cantina de um quartel militar. O objetivo principal foi substituir o controle analógico de fichas e cadernos por uma plataforma web moderna, centralizada e segura.

A aplicação permite o controle rigoroso de vendas diárias "fiadas", consolida os débitos acumulados de forma automática para o **Dia 01** e simplifica o processo de cobrança enviando mensagens personalizadas com chave Pix diretamente no WhatsApp do militar, sem a necessidade de digitação manual.

---

## ✨ Funcionalidades Chave

*   **🔒 Autenticação Administrativa (Login):** Proteção de dados sensíveis utilizando o sistema de autenticação nativo do Supabase. Apenas operadores autorizados acessam o terminal.
*   **🛒 Terminal de Saídas Dinâmico:** Registro rápido de vendas contendo seletores de produtos com preços e cálculos de valores em tempo real.
    *   *Salgado:* R\$ 10,00
    *   *Bolo de Pote:* R\$ 15,00
*   **📊 Balanço Consolidado (Módulo Dia 01):** Processamento inteligente que agrupa as compras do mês por militar e divide a listagem de clientes em duas abas táticas:
    *   `🔴 Contas em Aberto:` Exibe devedores e valores acumulados pendentes.
    *   `🟢 Recebidos no Mês:` Exibe o histórico de quem já quitou os débitos do período.
*   **💬 Cobrança Direcionada Nativa:** Integração com a API universal do WhatsApp (`wa.me`). Ao clicar, o sistema formata e abre uma nova janela com uma mensagem customizada contendo nome, quantidade de itens consumidos, valor exato devido e a chave Pix de recebimento.
*   **📝 Extrato Log Geral:** Histórico imutável de transações gravado na nuvem, exibindo data, hora detalhada e status de cada venda realizada.
*   **🖥️ Design Futurista & Responsivo:** Interface construída com padrão de design tático *Dark Mode*, utilizando estruturas em Grid que preenchem monitores de PC lado a lado e se adaptam perfeitamente (Mobile First) para celulares.

---

## 🚀 Tecnologias Utilizadas

O ecossistema do projeto foi montado unindo ferramentas modernas de desenvolvimento frontend e banco de dados na nuvem:

*   **Frontend:** [React.js](https://react.dev) (Hooks: `useState`, `useEffect`)
*   **Ferramenta de Build:** [Vite](https://vitejs.dev) (Rápido processamento e compilação)
*   **Ícones Dinâmicos:** [Lucide React](https://lucide.dev)
*   **Backend & Banco de Dados:** [Supabase](https://supabase.com) (PostgreSQL relacional na nuvem)
*   **Hospedagem / Deploy:** [Vercel](https://vercel.com)

---

## 📁 Estrutura de Pastas do Código

A arquitetura do projeto foi modularizada e dividida em componentes independentes para garantir a escalabilidade e fácil manutenção do software:

```text
├── src/
│   ├── components/
│   │   ├── AbaCobranca.jsx     # Gestão de devedores e quitados (Módulo Dia 01)
│   │   ├── AbaHistorico.jsx    # Log geral e extrato de transações
│   │   └── AbaVendas.jsx       # Formulários de lançamentos e cadastro de militares
│   ├── App.jsx                 # Motor principal, gerenciamento de estados e login
│   ├── Login.jsx               # Tela de autenticação administrativa do operador
│   ├── index.css               # Reset global do DOM e estilizações Dark Mode base
│   └── supabaseClient.js       # Arquivo de conexão de chaves com o banco Supabase
├── .env                        # Variáveis de ambiente protegidas (URL e Anon Key)
└── package.json                # Gerenciador de dependências e scripts do projeto
```

---

## 🛠️ Como Executar o Projeto Localmente

### 1. Clonar o Repositório e Instalar Pacotes
No terminal do seu sistema operacional, rode:
```bash
git clone https://github.com
cd sistema-quartel
npm install
```

### 2. Configurar o Banco de Dados (Supabase)
Crie um arquivo `.env` na raiz do seu projeto e insira as credenciais do seu painel do Supabase:
```text
VITE_SUPABASE_URL=sua_url_do_supabase
VITE_SUPABASE_ANON_KEY=sua_chave_anon_publica
```

### 3. Executar o Servidor de Desenvolvimento
Inicie a aplicação localmente rodando:
```bash
npm run dev
```
Abra o navegador no endereço exibido (geralmente `http://localhost:5173/`).

---

## 📄 Licença

Este projeto é de uso privado para fins de automação comercial de cantinas/conveniências de unidades militares. Desenvolvido com foco no aprendizado prático de engenharia de software Full Stack.

---
⭐ **Gostou do projeto?** Deixe uma estrela no repositório para apoiar o portfólio!
