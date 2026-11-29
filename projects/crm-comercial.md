# CRM Comercial & Pipeline de Qualificação de Leads

> **Status:** Em produção (Ferramenta Interna)  
> **Nota:** *O código-fonte deste projeto é privado por questões de sigilo operacional. Este documento detalha o problema resolvido, a arquitetura do motor de processamento e as práticas de engenharia aplicadas.*

---

## 1. Contexto
Uma operação comercial recebia frequentemente listas extensas de contatos brutos em arquivos CSV vindos de múltiplas fontes de captação. Antes de iniciar qualquer abordagem de vendas, a equipe precisava higienizar esses dados e distribuir os leads qualificados entre os responsáveis.

---

## 2. O Problema & Engenharia de Requisitos
A triagem manual em planilhas gerava gargalos severos e inconsistência nos dados enviados ao time comercial. A partir do levantamento de requisitos com a operação, foram definidos os seguintes objetivos:

* **Eliminação do Trabalho Manual Repetitivo:** Cada lote de CSV consumia cerca de 30 minutos de limpeza manual (remoção de duplicatas, padronização de campos e descarte de registros inválidos).
* **Validação de Domínio Próprio:** Necessidade de filtrar e validar regras específicas de negócio e formatação de contato antes que o lead entrasse no funil.
* **Visibilidade do Funil em Tempo Real:** Substituir planilhas estáticas por um quadro visual (Kanban) integrado a métricas de conversão para acompanhamento diário.
* **Confiabilidade e Manutenibilidade:** Como o motor de *parsing* lidava com arquivos externos de formatos variados, o sistema exigia cobertura de testes automatizados para evitar regressões.

---

## 3. A Solução & Arquitetura
Desenvolvi uma aplicação web modular de ponta a ponta dividida entre um motor determinístico de processamento de dados e uma interface operacional reativa:

1. **Motor de Parsing & Higienização em TypeScript:** Construí um pipeline de leitura e normalização de arquivos CSV no client-side com tipagem estrita, aplicando regras de validação de domínio, deduplicação e tratamento de exceções antes da persistência.
2. **Persistência & Sincronização em Tempo Real:** Integrei a aplicação ao **Firebase (Firestore)** para armazenar os leads qualificados e sincronizar instantaneamente as movimentações de cards entre os usuários.
3. **Interface Operacional (Kanban & Dashboard):** Desenvolvi em **React** e **TypeScript** um quadro Kanban para gestão das etapas do funil e um dashboard consolidando taxas de conversão e volume processado.
4. **Garantia de Qualidade (Testes Automatizados):** Estruturei o código sob arquitetura modular a partir de especificação formal de requisitos e implementei uma suíte de **testes automatizados** cobrindo os cenários críticos do *parser* e das regras de validação.

---

## 4. Tecnologias Utilizadas
* **Frontend:** React, TypeScript, Tailwind CSS
* **Backend & Banco de Dados:** Firebase (Firestore / Auth)
* **Qualidade & Engenharia:** Testes Automatizados, Especificação Formal de Requisitos, Arquitetura Modular

---

## 5. Resultados Alcançados
* **Ganho de Eficiência:** Redução de até **30 minutos no tempo de processamento por lote** de CSV, automatizando completamente a etapa de triagem.
* **Integridade de Dados:** Eliminação de leads duplicados ou fora do padrão comercial no funil de vendas graças às validações automatizadas.
* **Previsibilidade Operacional:** Centralização do acompanhamento comercial em um único fluxo visual com métricas atualizadas em tempo real.

---

[← Voltar para o Perfil Principal](../README.md)
