# 🍔 Sistema de Gestão e Atendimento - Hamburgueria

Documentação técnica de Engenharia de Software e especificação completa de requisitos para o sistema de gestão, vendas e atendimento de hamburgueria. O projeto padroniza especificações textuais de Casos de Uso (UC) e seus respetivos Diagramas de Atividades UML 2.0.

---

## 🛠️ Tecnologias e Ferramentas Utilizadas

* **Linguagem de Modelagem:** UML 2.0 (PlantUML)
* **Editor de Código:** Visual Studio Code
* **Extensão:** PlantUML Extension (`jebbs.plantuml`)
* **Formatos de Saída:** Ficheiros de especificação `.puml` e vetores gráficos `.svg`
* **Controle de Versão:** Git / GitHub (ou GitLab)

---

## 📂 Estrutura do Repositório

```text
├── OUT/                                    # Ficheiros gráficos exportados em formato SVG
│   ├── DiagramaAtividade_UC01_CriarConta.svg
│   ├── DiagramaAtividade_UC02_EfetuarLogin.svg
│   └── ... (UC03 a UC26 em .svg)
├── UC01_CriarConta.puml                   # Especificações textuais dos casos de uso
├── UC02_EfetuarLogin.puml
├── ... (UC03 a UC26 em .puml)
├── DiagramaAtividade_UC01_CriarConta.puml  # Diagramas de atividades em código PlantUML
├── DiagramaAtividade_UC02_EfetuarLogin.puml
├── ... (UC03 a UC26 em .puml)
└── README.md                               # Documentação geral do repositório


 ## ✅ O Que Já Foi Concluído (100%)

Todos os **26 Casos de Uso** foram totalmente documentados, padronizados e validados:

### 📱 Módulo do Cliente (Atendimento On-line & Autoatendimento)
- [x] **UC01 - Criar Conta:** Cadastro inicial de clientes com validação de dados.
- [x] **UC02 - Efetuar Login:** Autenticação local e via provedores externos (Google/Outlook).
- [x] **UC03 - Gerenciar Conta:** Alteração de dados cadastrais e senha.
- [x] **UC04 - Recuperar Senha:** Envio de código/link de redefinição de acesso.
- [x] **UC05 - Gerenciar Carrinho de Compras:** Adição, remoção e personalização de itens.
- [x] **UC06 - Finalizar Pedido On-line:** Seleção de endereço, frete, cupom e pagamento.
- [x] **UC07 - Acompanhar Pedido:** Rastreamento do status de produção e entrega.
- [x] **UC08 - Solicitar Cancelamento de Pedido:** Pedido de cancelamento pelo cliente.
- [x] **UC09 - Avaliar Pedido:** Avaliação de qualidade, entrega e atendimento.
- [x] **UC10 - Consultar Histórico de Pedidos:** Revisualização e repetição de pedidos.
- [x] **UC11 - Gerenciar Favoritos:** Marcação de produtos e pedidos favoritos.

### 🏪 Módulo Operacional (Atendimento, Cozinha e Entregas)
- [x] **UC12 - Gerenciar Pedidos:** Painel geral para aceite, recusa e avanço de status.
- [x] **UC13 - Analisar Cancelamento de Pedido:** Decisão de cancelamento, taxas e estornos.
- [x] **UC14 - Exibir Fila de Produção da Cozinha:** Sistema de exibição KDS para cozinheiros.
- [x] **UC15 - Gerenciar Entregas:** Atribuição de entregadores, rotas e chave de confirmação.
- [x] **UC16 - Gerenciar Atendimento Presencial e Caixa:** Frente de caixa (POS) e comanda.

### ⚙️ Módulo Administrativo e Gerencial
- [x] **UC17 - Gerenciar Usuários:** Controle de perfis e acessos de colaboradores.
- [x] **UC18 - Gerenciar Produtos:** Cadastro de itens do cardápio e ficha técnica.
- [x] **UC19 - Gerenciar Insumos:** Cadastro de matérias-primas e unidades de medida.
- [x] **UC20 - Gerenciar Estoque:** Entradas, saídas manuais e baixa automática por venda.
- [x] **UC21 - Gerenciar Promoções:** Criação de cupons e regras de desconto.
- [x] **UC22 - Gerenciar Programa de Fidelidade:** Regras de pontos e catálogo de resgate.
- [x] **UC23 - Gerenciar Endereços de Entrega e Frete:** Zonas de cobertura e taxas.
- [x] **UC24 - Gerenciar Horários de Funcionamento:** Limites de pedidos e grade semanal.
- [x] **UC25 - Gerenciar Cardápio On-line:** Reordenação e destaques visuais do menu.
- [x] **UC26 - Visualizar Relatórios Gerenciais:** Métricas de faturamento e desempenho.

---

## 📌 O Que Falta Fazer (Roadmap Completo do Trabalho)

### 1. Versionamento Remoto & Git (Etapa Imediata)
- [ ] Inicializar o repositório local (`git init`).
- [ ] Criar o repositório remoto no GitHub ou GitLab.
- [ ] Adicionar os arquivos, realizar o commit inicial e fazer o `git push -u origin main`.
- [ ] Garantir que a pasta `out/` com todos os 26 arquivos `.svg` esteja versionada.

### 2. Finalização da Documentação Acadêmica de Engenharia de Software
- [ ] **Diagrama Geral de Casos de Uso (UML Use Case Diagram):** Criar o diagrama macro integrando todos os atores (Cliente, Atendente, Cozinheiro, Entregador, Caixa e Gerente) com os 26 Casos de Uso e suas relações (`<<include>>` e `<<extend>>`).
- [ ] **Documento do Catálogo de Requisitos (R2 / AR):** Compilar a lista de Requisitos Funcionais (RF) e Requisitos Não Funcionais (RNF - desempenho, segurança, disponibilidade, usabilidade) alinhados aos UCs.
- [ ] **Matriz de Rastreabilidade de Requisitos:** Mapear a relação entre Requisitos Funcionais $\leftrightarrow$ Casos de Uso $\leftrightarrow$ Regras de Negócio.
- [ ] **Validação Cruzada de Links:** Revisar a abertura dos diagramas `.svg` na pasta `OUT/` através dos hyperlinks configurados na Seção 6 das especificações textuais (`.puml`).

### 3. Modelagem de Dados & Arquitetura
- [ ] **Modelo Entidade-Relacionamento (MER / DER):** Criar os diagramas de Banco de Dados relacionando entidades principais (Usuário, Pedido, Produto, Insumo, Estoque, Cupom, Endereço, Avaliação).
- [ ] **Arquitetura do Sistema:** Definir o padrão arquitetural (ex: MVC, Microserviços ou Monolito Modular) e diagrama de implantação.

### 4. Prototipagem e Interface do Usuário (UI/UX)
- [ ] **Wireframes & Protótipo de Alta Fidelidade (Figma):** Desenhar as telas baseadas na Seção 9 (`PROTÓTIPO`) de cada caso de uso:
  - App/Web Cliente (Catálogo, Carrinho, Checkout, Rastreio).
  - Painel de Atendimento On-line e Gestão de Cancel
