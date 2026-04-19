# Cozinha Pet Afetiva - Sistema de Gestão e Orçamentos Dinâmicos

Este repositório documenta o desenvolvimento técnico de uma plataforma voltada à automação de orçamentos para nutrição pet personalizada. O projeto foca na transformação de processos manuais em um fluxo digital escalável, priorizando segurança, performance e experiência do usuário.

## 🚀 O Desafio Técnico
O principal desafio foi converter regras de negócio complexas — que envolvem biometria animal, logística e gestão de insumos — em um algoritmo de cálculo em tempo real, mantendo a interface leve e intuitiva para o responsável pelo pet.

## 🛠️ Stack Tecnológica
- **Frontend:** HTML5, CSS3 e JavaScript (Vanilla).
- **Arquitetura de Rede:** Topologia em Estrela com microsegmentação de camadas.
- **Segurança:** Implementação de WAF, protocolos TLS 1.2+ e conformidade com a LGPD.
- **Modelagem:** Diagramas UML e Banco de Dados Relacional.

## 🧠 Engenharia de Requisitos
O sistema foi estruturado para atender a uma série de regras de negócio automatizadas:

- **Algoritmo Nutricional:** Cálculo automático da necessidade calórica e gramatura baseado no perfil biométrico (peso/idade).
- **Motor de Precificação:** Lógica de economia de escala aplicada dinamicamente conforme a duração do plano contratado.
- **Inteligência Logística:** Sistema de cálculo de frete baseado em geolocalização e raio de atendimento.
- **Gestão de Taxas:** Aplicação de variáveis financeiras para perfis etários específicos e custos de fracionamento de embalagens.
- **Gateway de Conversão:** Integração com APIs de mensageria para fechamento de pedidos.

## 🌐 Arquitetura e Segurança
A infraestrutura foi desenhada para garantir a integridade dos dados e a disponibilidade do serviço:

- **Isolamento em Camadas (VLANs):** Divisão estrita entre a camada pública (DMZ), a camada de aplicação e o banco de dados.
- **Segurança de Perímetro:** Uso de Firewall e WAF para proteção contra vulnerabilidades comuns da web (como SQL Injection).
- **Persistência Local:** Utilização de `localStorage` para garantir que o progresso do usuário não seja perdido durante o fluxo do orçamento.

## 🗄️ Modelagem de Dados
O modelo de dados (DER) foi normalizado para suportar a complexidade do negócio, permitindo que um **Responsável** gerencie múltiplos perfis de pets, cada um com sua dieta e plano financeiro específicos.

## 🎨 Design e UX
O projeto segue uma abordagem *Mobile-First*, com um fluxo guiado (*Wizard*) que reduz a carga cognitiva do usuário, transformando o preenchimento de dados técnicos em uma jornada fluida de 4 etapas.

---
**Projeto desenvolvido como parte da avaliação interdisciplinar do curso de ADS - UNIBRA (2026).**