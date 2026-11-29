# Plataforma de Cardápio Digital & Gestão de Pedidos

> **Status:** Em produção (Cliente Comercial Real)  
> **Acesso à Aplicação:** [cardapio-online-tau-ruby.vercel.app](https://cardapio-online-tau-ruby.vercel.app)  
> **Nota:** *O código-fonte deste projeto é privado por questões de sigilo comercial. Este documento detalha a engenharia de requisitos, a arquitetura da solução e as decisões técnicas tomadas durante o desenvolvimento.*

---

## 1. Contexto
Um estabelecimento comercial local precisava digitalizar o seu catálogo de produtos e automatizar o recebimento de pedidos. Até então, toda a operação de vendas dependia de atendimento manual via mensagens diretas, o que gerava filas de resposta em horários de pico e dificultava o controle diário do que saía do estoque.

---

## 2. O Problema & Engenharia de Requisitos
Antes de escrever a primeira linha de código, conduzi o **levantamento e a especificação formal de requisitos** diretamente com o cliente para mapear tanto as dores operacionais quanto as restrições técnicas do negócio:

* **Restrição de Orçamento (Custo Zero de Infraestrutura):** O cliente não podia arcar com mensalidades de servidores dedicados ou bancos de dados gerenciados em nuvem no estágio inicial da operação.
* **Curva de Aprendizado Zero:** A equipe interna do estabelecimento não tinha familiaridade com painéis administrativos complexos ou sistemas ERP, mas já utilizava planilhas no dia a dia para conferir finanças e estoque.
* **Latência de Resposta (Perda de Vendas):** Os pedidos precisavam notificar os atendentes no exato momento da finalização pelo cliente para evitar atrasos no preparo.
* **Experiência Mobile-First:** Mais de 90% dos acessos ocorreriam via smartphones em conexões móveis (4G/5G), exigindo carregamento instantâneo e navegação fluida sem recarregamento de página.

---

## 3. A Solução & Decisões de Arquitetura
Com base na especificação de requisitos validada com o cliente, arquitetei uma solução web desacoplada focada em **custo operacional zero, alta performance e facilidade de adoção**:

1. **Frontend Reativo & Gestão de Estado:** Desenvolvi a vitrine e o carrinho de compras em **Next.js** e **TypeScript**, utilizando **Zustand** para gerenciar o estado global do carrinho e cálculos de adicionais/observações em tempo real sem latência.
2. **Gestão de Catálogo Desacoplada:** Integrei o **Sanity CMS** como *headless CMS* para permitir que o cliente ativasse/desativasse produtos, alterasse preços e atualizasse fotos de forma visual e segura, sem risco de quebrar o layout.
3. **Trade-off Arquitetural — Google Sheets API como Persistência:** Em vez de provisionar um banco relacional tradicional (que geraria custo de hospedagem e exigiria construir um painel administrativo do zero), projetei um pipeline que conecta o frontend diretamente à **Google Sheets API**. Cada pedido finalizado grava uma nova linha estruturada na planilha do cliente e atualiza os indicadores de controle automaticamente, permitindo que a equipe operasse o sistema em uma interface que já dominava.
4. **Alertas Instantâneos via Webhooks HTTP:** Para eliminar a necessidade de a equipe ficar atualizando a planilha manualmente, implementei disparos automáticos de notificações push via **ntfy.sh** (requisições HTTP). Assim que o cliente fecha o pedido, o celular/computador do balcão recebe um alerta sonoro imediato com o resumo completo da venda.

---

## 4. Tecnologias Utilizadas
* **Frontend:** Next.js (App Router), React, TypeScript, Tailwind CSS
* **Gerenciamento de Estado:** Zustand
* **CMS Headless:** Sanity CMS
* **Persistência & Integrações:** Google Sheets API, Webhooks HTTP (`ntfy.sh`)
* **Deploy & Hospedagem:** Docker, Vercel (CI/CD integrado)

---

## 5. Resultados Alcançados
* **Performance Técnica:** Pontuação de **92/100 no Google PageSpeed Insights (Mobile)**, garantindo carregamento rápido mesmo em redes móveis instáveis.
* **Custo Operacional Zero:** Arquitetura 100% sustentada em camadas gratuitas e APIs serverless, eliminando custos fixos de servidor para o cliente.
* **Adoção Imediata:** Zero necessidade de treinamento da equipe, pois o acompanhamento de pedidos e estoque passou a ocorrer diretamente no Google Sheets.
* **Agilidade no Atendimento:** Pedidos que antes demoravam cerca de 15 minutos de atendimento agora demoram apenas 5 minutos.

---

[← Voltar para o Perfil Principal](../README.md)
