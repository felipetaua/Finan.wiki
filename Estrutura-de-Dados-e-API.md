# Estrutura de Dados e API

Nossa estrutura de dados foi projetada para garantir que as transações financeiras e o progresso educacional estejam sempre vinculados ao perfil do usuário, garantindo integridade e performance.

### Coleção: Users (Usuários)
Armazena as informações de perfil, preferências e status de assinatura.

| Campo | Tipo | Descrição |
| :--- | :--- | :--- |
| `id` | UUID | Identificador único do usuário. |
| `name` | String | Nome completo. |
| `email` | String | E-mail vinculado à conta. |
| `plan_type` | String | Tipo de plano: `free` ou `premium`. |
| `xp_total` | Number | Experiência acumulada na trilha de aprendizado. |
| `level` | Number | Nível atual do usuário na gamificação. |

---

### Coleção: Transactions (Transações)
Controle de entradas e saídas financeiras.

| Campo | Tipo | Descrição |
| :--- | :--- | :--- |
| `id` | UUID | Identificador da transação. |
| `user_id` | UUID | Relacionamento com o usuário dono do registro. |
| `type` | String | `income` (receita) ou `expense` (despesa). |
| `category` | String | Ex: Alimentação, Lazer, Saúde, Salário. |
| `value` | Double | Valor da movimentação. |
| `date` | Timestamp | Data e hora do registro. |
| `description` | String | Breve anotação do usuário. |

---

### Coleção: User_Progress (Progresso na Trilha)
Registra quais lições o usuário já completou.

| Campo | Tipo | Descrição |
| :--- | :--- | :--- |
| `id` | UUID | Identificador do registro de progresso. |
| `user_id` | UUID | Relacionamento com o usuário. |
| `module_id` | String | Identificador do módulo (ex: 'intro_financas'). |
| `lessons_completed` | Array | Lista de IDs das lições concluídas. |
| `last_accessed` | Timestamp | Data do último acesso ao módulo. |

---

### Autenticação
Utilizaremos o **Firebase Auth** para gerenciar o acesso.
* **Métodos:** E-mail/Senha e Google Login.
* **Segurança:** Todas as requisições ao banco devem passar por regras de validação que garantam que um usuário só pode ler/escrever seus próprios dados (`request.auth.uid == resource.data.user_id`).
