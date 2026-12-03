# 👗 AtelierFlow ERP & PDV — Sistema de Gestão para Varejo de Moda

Sistema web completo de **ERP (Planejamento de Recursos Empresariais)** e **PDV (Frente de Caixa)** desenvolvido sob medida para lojas de vestuário e boutiques. O projeto resolve o principal gargalo operacional do varejo de moda: o controle granular de **grades de variação (Cor × Tamanho)** integrado diretamente ao caixa e ao relacionamento com o cliente (CRM).

🔗 **[Acessar Demonstração Interativa (Live Demo)](https://jcbdcarlos12-commits.github.io/atelierflow-erp-pdv/)**

---

## 🎯 Problema de Negócio Resolvido

Lojas de roupas enfrentam rupturas de estoque e perda de vendas quando controlam produtos apenas por unidade genérica. O **AtelierFlow** estrutura cada peça em uma matriz de SKU dinâmica (**Produto → Cor → Tamanho PP ao GG**), garantindo baixa automática exata no momento da venda e visibilidade imediata de itens críticos.

---

## 🚀 Funcionalidades Principais

* **📊 Dashboard Executivo:**
  * KPIs em tempo real: Faturamento do dia, Ticket Médio, Volume de Peças Vendidas e Alertas de Estoque Baixo.
  * Gráfico analítico interativo (visão de 7 dias e mensal) e ranking de curva ABC (peças mais vendidas).
* **📦 Gestão de Estoque com Grade Dinâmica (SKU):**
  * Cadastro e edição de produtos com seletor visual de cores e matriz individual de quantidades por tamanho (`PP`, `P`, `M`, `G`, `GG`).
  * Ajuste rápido de inventário diretamente na tabela (`+` / `-`) e filtros por categoria ou status de estoque.
* **🛒 Frente de Caixa (PDV) Integrado:**
  * Busca rápida por nome ou SKU e bloqueio automático de variações esgotadas.
  * Aplicação de descontos em percentual (`%`) ou valor fixo (`R$`).
  * Múltiplas formas de pagamento (PIX, Cartão de Crédito com parcelamento, Débito e Dinheiro com cálculo automático de troco).
  * Baixa automática na grade do estoque e geração de **comprovante não-fiscal imprimível**.
* **👥 CRM de Clientes & Histórico:**
  * Base de clientes com registro de preferência de tamanho para atendimento consultivo.
  * Cálculo automático de **LTV (Lifetime Value / Total Gasto)** e histórico detalhado de pedidos por cliente.
* **📑 Relatórios Gerenciais & Auditoria:**
  * Filtros por período e forma de pagamento, estorno de vendas (com devolução automática das peças à grade) e exportação de dados em **CSV** para análise em Excel/Power BI.

---

## 🛠️ Tecnologias e Arquitetura

* **Front-end:** HTML5 Semântico, Tailwind CSS (Design System responsivo e moderno) e JavaScript (ES6+ Vanilla).
* **Persistência de Dados:** Arquitetura orientada a estado com armazenamento local (`LocalStorage`), permitindo testes completos com dados pré-populados e reset seguro de ambiente.
* **Visualização de Dados:** Chart.js para gráficos dinâmicos e Lucide Icons para interface limpa.

---

## 📸 Preview do Sistema
<img width="1871" height="950" alt="Captura de Tela (271)" src="https://github.com/user-attachments/assets/f64f56b1-5514-411e-a613-51824a897b03" />


> *Adicione aqui capturas de tela do Dashboard e do PDV após subir os prints na pasta `assets/`.*

---

## 👨‍💻 Autor

Desenvolvido por **Jefferson Carlos**  
[LinkedIn](https://www.linkedin.com/in/jefferson-carlos-77637829a) • [GitHub](https://github.com/jcbdcarlos12-commits)
