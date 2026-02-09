# 1. Visão Geral

O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.
# 2. Diagrama de Classes

O diagrama abaixo oferece uma representação visual do modelo.

<img alt="Imagem do diagrama de classes do sistema de infração indisciplinar" src="https://github.com/user-attachments/assets/ce5b70db-767e-4ad4-90c8-f8fffdd23c0a" />


# 3. Catálogo de Interfaces
A seguir, uma descrição detalhada de cada interface, suas responsabilidades.


| **Interface** | **Descrição** | 
| :--- | :--- |
| **IAutoridade** | Representa um papel com autoridade para atuar em processos disciplinares.|  
| **ISolicitanteInfracao** | Define quem pode solicitar o registro de uma infração.|  
| **IPodeAssinarInfracao** | Define quem pode assinar uma infração registrada. |  
| **IPodeCancelarMatricula** | Define quem pode cancelar a matrícula de um aluno. |  

# 4. Catálogo de Classes
A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.

| **Classe** | **Descrição** | **Atributos principais / Métodos principais** | 
| :--- | :--- | :--- |
| **Pessoa** | Superclasse que representa qualquer pessoa que interage com o sistema. | nome, cpf, email, telefone  | 
| **Aluno** | Subclasse de Pessoa. Representa o estudante que pode cometer infrações e receber notificações. | matricula, turma, curso | 
| **Responsavel** | Subclasse de Pessoa. Representa o responsável legal pelo aluno, podendo receber notificações. | (herda atributos de Pessoa) | 
| **Servidor** | Subclasse de Pessoa. Representa um funcionário da instituição com um cargo definido. | cargo | 
| **Professor** |Subclasse de Servidor. Pode solicitar infrações no sistema. | (herda atributos de Servidor) | 
| **Coordenador** | Subclasse de Servidor. Pode solicitar e assinar infrações.| (herda atributos de Servidor) | 
| **Direcao** | Subclasse de Servidor. Possui autoridade máxima para assinar infrações e cancelar matrícula.| (herda atributos de Servidor) | 
| **Curso** |Representa um curso ao qual os alunos estão vinculados. | nome | 
| **Infração** | Representa uma infração disciplinar cometida por um aluno e registrada por uma autoridade. | aluno, servidorSolicitante, servidorAssinante, data |
| **Notificação** | Representa uma notificação enviada aos envolvidos sobre uma infração. | id, tipo, mensagem, dataEnvio, lida, infracao, destinatarios |
| **ServiçoDisciplinar** | Serviço responsável por orquestrar o fluxo disciplinar do sistema e executar operações disciplinares. | RegistrarInfracao(), AssinarInfracao(), CancelarMatricula() |


# 5. Dicionário de Dados
Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.

| Classe | Atributo | Tipo | Descrição | Regras/Restrições |
|--------|----------|------|-----------|--------------------|
| Pessoa | nome | String(100) | Nome completo da pessoa. | Obrigatório |
| Pessoa | cpf | String(14) | CPF da pessoa. | Obrigatório, Único |
| Pessoa | email | String(100) | Email para contato e notificações. | Obrigatório |
| Pessoa | telefone | String(20) | Telefone para contato. | Opcional |
| Aluno | matricula | String(50) | Matrícula única do aluno. | Obrigatório, Único |
| Aluno | turma | String(50) | Turma em que o aluno está matriculado. | Obrigatório |
| Aluno | curso | Curso | Curso ao qual o aluno pertence. | Obrigatório |
| Servidor | cargo | TipoCargo | Cargo do servidor na instituição. | Obrigatório |
| Curso | nome | String(100) | Nome do curso. | Obrigatório |
| Infracao | aluno | Aluno | Aluno que cometeu a infração. | Obrigatório |
| Infracao | servidorSolicitante | IAutoridade | Autoridade que registrou a infração. | Obrigatório |
| Infracao | servidorAssinante | IAutoridade | Autoridade que assinou a infração. | Obrigatório após assinatura |
| Infracao | data | Date | Data em que a infração foi registrada. | Obrigatório |
| Notificacao | id | int | Identificador da notificação. | Chave primária |
| Notificacao | tipo | TipoNotificacao | Tipo da notificação enviada. | Obrigatório |
| Notificacao | mensagem | String(500) | Conteúdo da notificação. | Obrigatório |
| Notificacao | dataEnvio | Date | Data de envio da notificação. | Obrigatório |
| Notificacao | lida | bool | Indica se a notificação foi lida. | Valor padrão: false |
| Notificacao | infracao | Infracao | Infração relacionada à notificação. | Obrigatório |
| Notificacao | destinatarios | List<Pessoa> | Pessoas que receberão a notificação. | Obrigatório |

