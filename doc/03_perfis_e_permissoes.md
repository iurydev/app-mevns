# Perfis, Permissões e Estrutura Funcional

## Perfis de Usuário
O sistema possuirá diferentes níveis de acesso baseados em papéis:
1. **ADM**: Acesso total a configurações, relatórios globais de faturamento, e gerenciamento do sistema.
2. **Médico / Especialista**: Acesso apenas aos prontuários dos pacientes sob seus cuidados, agenda pessoal para agendamentos (online e presenciais) e emissão de receitas.
3. **Atendente**: Gerenciamento da fila de pacientes, aprovação de cadastros, chat administrativo com os pacientes, remanejamento de agendas.
4. **Financeiro**: Acesso à módulos de receitas, pagamentos realizados, geração de relatórios de entrada/saída faturada.
5. **Paciente**: Consulta as próprias informações, recebe alertas e acessa seus planos (Free ou Pro).

## Tipos de Planos para o Paciente

### Plano Free
- Cadastro na plataforma e criação de perfil base.
- Serviços mais básicos (Listagem e agendamento de consultas presenciais e online).
- Acesso à loja/serviços avulsos (não participa da linha de cuidados contínuos dos programas premium).
- *Pendência: Definir se pacientes Free recebem indicações genéricas de vitaminas sem consulta.*

### Plano Pro
- Tudo o que o plano Free possui.
- Entrada em modelos de acompanhamento personalizados, como o **AFINE-SE**.
- Gerenciamento profundo de gamificação e estilo de vida (visão geral e diária de evolução do paciente na dieta, psicológico, peso e outras medidas).

## Escopo Administrativo (Backoffice)
- **Gestão de Serviços**: CRUD de serviços avulsos de procedimentos estéticos, terapia ou nutrição que podem ser realizados.
- **Gestão de Planos**: CRUD de combos unificados (Ex: Criação do plano "AFINE-SE" contendo N consultas, dietas X, retornos Y).
- **Gestão de Colaboradores**: CRUD de funcionários da clínica com controle de perfil/permissões.
- **Gestão Financeira**: Visualização do faturamento, controle dos pagamentos gerados pelas compras de planos e agendamentos no app.
