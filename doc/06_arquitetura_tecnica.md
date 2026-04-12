# Arquitetura e Escopo Técnico 

Após a concepção do produto (Lean Inception), estas são as premissas tecnológicas fundamentais para desenvolver e construir tecnicamente o Mevns.

## 1. A Divisão dos Sistemas e a Tech Stack (Flutter + Serverpod)
A melhor escolha para consistência de código usando a mesma linguagem (Dart) de ponta a ponta:
- **Front-end Unificado (Flutter):** Utilizado para construir tanto o App Móvel (Paciente) recebendo compilação nativa premium para Android/iOS, quanto o Painel Web (Backoffice) utilizado na clínica de forma robusta por administradores/médicos em ambiente web/desktop.
- **Backend / API (Serverpod):** O motor por trás de toda plataforma. Será desenhado nativamente para o ecossistema Flutter. Fornece geração de código, gerenciamento de banco e as validações das integrações de frete/pagamento e do motor de IA.
- **Banco de Dados:** **PostgreSQL** será o banco oficial atrelado nativamente e orquestrado direto pelo Serverpod para garantir a segurança implícita e escalabilidade de dados delicados e faturamentos.

## 2. Abordagem de Inteligência Artificial
A IA atuará no processo de "Match" Inicial. 
1. Dra. Milena cria conteúdos (receitas/vitaminas) no painel, incluindo "Tags" médicas que vão para o Postgres via Serverpod.
2. Paciente iniciante (free) preenche formulários pelo App feito em Flutter.
3. Backend Serverpod aciona LLM via API (OpenAI/Gemini) funcionando como "agente de filtragem", avaliando os dados dos pacientes e batendo com a listagem de receitas que já estão no Postgres, devolvendo com garantia.

## 3. Logística e Pagamentos 
- **Logística:** Integração de API externa direto no servidor Serverpod para cálculo.
- **Pagamentos:** Checkout final e fluxos também reportados pelos gateways para o ecossistema.

## 4. Próximo Passo Oficial
Com a stack validada definitivamente de forma madura sob o guarda-chuvas Dart/Flutter/Serverpod, foi iniciado o plano oficial técnico da fase 1.
