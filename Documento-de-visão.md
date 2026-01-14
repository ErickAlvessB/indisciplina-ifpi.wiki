# 1. Escopo do Projeto
O seguinte projeto produzirá um sistema de gerenciamentos de indisciplinas dos alunos do Instituto Federal do Piauí. No sistema, será possível gerenciar as indisciplinas — criar, atualizar, deletar, visualizar. O sistema oferecerá diferentes níveis de acessos, para alunos, professores, coordenadores, secretários e país dos alunos. Cada nível de acesso possuirá diferentes funcionalidades. O sistema estará de acordo com as normas de conduta e o regime disciplinar do instituição. O projeto não incluirá integração de sistemas de boletins de alunos, não incluirá módulo de gerenciamento de matrículas, não incluirá histórico acadêmico geral, não será desenvolvido aplicativo para dispositivos móveis. 


# 2. Problema
A ausência de um sistema de um sistema integrado para gerenciamentos de indisciplinas prejudica o acompanhamento dos alunos. Atualmente, o controle das ocorrências disciplinares é feito pelo SUAP(Sistema Unificado de Administração Pública), no entanto a ferramenta mostra-se insuficiente. A ferramenta unificada não fornece acesso das informações aos país dos alunos. O processo de solicitação professor-coordenador é feito, na maioria das vezes, informalmente, perdas de informações são consequências. 

## 2.2 Problemas a serem resolvidos
|   |   |
|---|---|
| **O problema é**|A ineficiência no registro, rastreamento e comunicação das ocorrências disciplinares.|
| **O que afeta**|Pais de Alunos: Falta de visibilidade para acompanhamento. Discentes: Inconsistência no tratamento das indisciplinas. Docentes: Dificuldade no registro e comunicação informal. Coordenadores: Sobrecarga de trabalho na consolidação manual dos dados e perda de informações.|
| **O impacto do problema é** |Risco de Informação: Perda de dados e histórico de ocorrências. Desalinhamento: Falta de comunicação efetiva entre escola e família (pais).|
| **Uma solução seria**|Desenvolver um novo sistema resolvendo a lacuna de comunicação e gerenciamento|


# 3. Descrição da Parte Interessada e do Usuário
## 3.1 Resumo das Partes Interessadas.

Esta seção descreve os grupos que interagirão diretamente com o novo sistema de gerenciamento de indisciplinas e suas principais necessidades.

| Grupo de Usuário | Descrição da Interação | Necessidade Chave no Novo Sistema |
| :--- | :--- | :--- |
| **Professores** | Docentes responsáveis pelo registro inicial das ocorrências e comunicação de encaminhamento. | **Simplicidade e Padronização** no registro e comunicação rastreável com o Coordenador. |
| **Coordenadores** | Gestores do processo disciplinar; responsáveis pela validação, acompanhamento e geração de relatórios. | **Visibilidade Total e Rastreabilidade** do histórico de ocorrências de cada aluno para tomada de decisão. |
| **Pais** | Responsáveis que necessitam acompanhar o histórico disciplinar e as notificações em tempo hábil. | **Acesso Seguro e Transparente** e notificações em tempo real sobre ocorrências. |
| **Alunos** | Usuários que são objeto do registro e precisam de transparência no processo. | **Clareza e Notificação** sobre o próprio histórico e fácil acesso às regras disciplinares da instituição. |
| **Secretários** | Pessoal de apoio que pode auxiliar na geração de documentos oficiais e manutenção de registros. | **Facilidade na Emissão** de relatórios e documentos legais relacionados às ocorrências. |

# 4. Visão Geral do Produto

## 4.1 Perspectiva do Produto
Este sistema tem como objetivo facilitar o gerenciamento das ocorrências disciplinares. O sistema em questão utilizaria dados fornecidos pelo SUAP(Sistema Unificado de Administração Pública). No sistema, diferentes tipos de usuário possuirão diferentes funcionalidades, cabe aos professores enviar solicitações de indisciplinas, analisar seu histórico de solicitações, aos coordenadores gerar relatórios, quais alunos mais recebem disciplinas, quais professores mais enviam solicitações, etc, aplicar indisciplinas, aos país e alunos analisar suas informações de indisciplinas, a motivação, a penalidade, etc.  

## 4.2 Resumo dos Recursos
### 4.2.1 Recursos Comuns (Integração)
Integração com SUAP: Utilização de dados fornecidos pelo SUAP como base para o novo sistema.

Gerenciamento de Perfis: Controle de acesso baseado no tipo de usuário (Professor, Coordenador, Pai/Aluno) e permissões.

### 4.2.2 Recursos para o Docente (Professor)
Registro de Ocorrência: Funcionalidade para o envio rápido e formal de solicitações de indisciplinas.

Visualização de Histórico Pessoal: Acesso ao histórico de ocorrências registradas pelo próprio professor (solicitações enviadas) e seu status.

### 4.2.3 Recursos para o Coordenador
Painel de Gerenciamento: Visão consolidada de todas as ocorrências pendentes e em andamento.

Aplicação de Penalidade: Ferramenta para aplicar, registrar e rastrear a penalidade associada à indisciplina.

Geração de Relatórios Dinâmicos: Capacidade de gerar relatórios para análise de tendências.

### 4.2.4 Recursos para os Pais e Alunos
Acesso à Informação: Visualização das ocorrências disciplinares associadas ao aluno.
Detalhes da Ocorrência: Consulta à motivação, à penalidade aplicada e ao status de resolução da indisciplina.

# 5. Recursos do Produto(Funcionalidades)

## 5.1 Funcionalidades de Integração e Sistema
| ID | Funcionalidade | Descrição | 
| ---| -------------- | --------- | 
| F-1.1| Integração de Dados de Usuário | O sistema deve se conectar ao SUAP para importar e manter atualizados os cadastros de: Alunos, Docentes, Coordenadores e Cursos.|
| F-1.2 | Autenticação | Todos os usuários devem ser autenticados usando as credenciais do SUAP para garantir a segurança.|
| F-1.3 | Gerenciamento de Perfis | O sistema deve reconhecer e aplicar as permissões de acesso com base no perfil do usuário
## 5.2 Funcionalidades para o Docente
| ID | Funcionalidade | Descrição | 
| -- | -------------- | --------- | 
| F-2.1 | Registro de Ocorrência | Um formulário simplificado para o professor registrar detalhes de uma indisciplina | 
| F-2.2 | Encaminhamento ao Coordenador | Após o registro, a ocorrência deve ser automaticamente encaminhada ao Coordenador responsável pelo curso | 
| F-2.3 | Consulta ao Status de Solicitação | O professor deve conseguir visualizar todas as ocorrências que ele mesmo registrou, bem como o status atual| 

## 5.3 Funcionalidades para o Coordenador
| ID | Funcionalidade | Descrição | 
| -- | -------------- | --------- | 
| F-3.1 | Painel de Ocorrências Pendentes | Uma área para visualizar todas as ocorrências recém-enviadas e que requerem validação ou ação. | 
| F-3.2 | Validação e Aplicação de Penalidade | Funcionalidade para validar a ocorrência, aplicar a penalidade cabível e registrar o processo de comunicação. | 
| F-3.3 | Geração de Relatórios Analíticos | Ferramenta para gerar relatórios personalizados para auxiliar na tomada de decisão pedagógica.| 
| F-3.4 | Gestão do Histórico do Aluno | Acesso completo e consolidado ao histórico disciplinar de um aluno específico, com filtros por período e tipo de ocorrência. | 

## 5.4 Funcionalidades para Pais e Alunos
| ID | Funcionalidade | Descrição | 
| -- | -------------- | --------- | 
| F-4.1 | Visualização do Histórico (Externo) | Uma interface onde Pais e Alunos podem visualizar apenas as ocorrências disciplinares relacionadas ao aluno. | 
| F-4.2 | Detalhes da Ocorrência | Para cada registro, deve ser exibido o tipo de indisciplina, a motivação, a data de registro e a penalidade aplicada pelo Coordenador. | 
| F-4.3 | Notificações Automatizadas | Envio de notificação aos pais sempre que uma nova ocorrência for validada e aplicada.| 

# 6. Fluxos do negócios
## 6.1 Fluxo do cadastro de uma indisciplina até a sanção

### 6.1.1 Professor observa uma indisciplina
O professor presencia ou toma conhecimento de um comportamento indisciplinado praticado por um aluno.
O professor comunica a ocorrência ao Coordenador de Curso.

### 6.1.2 Atuação da Coordenação (Coordenador de Curso)
#### 6.1.2.1 Responsabilidades da Coordenação
Receber a comunicação da ocorrência.
Registrar a indisciplina no sistema (SUAP ou sistema equivalente).
Avaliar a gravidade da infração.

#### 6.1.2.2 Competência da Coordenação
Aplicar Advertência Oral.(Conforme práticas institucionais, como no IFPI — Instituto Federal do Piauí)

#### 6.1.2.3 Procedimentos
Registrar formalmente a advertência oral, quando necessário, para controle disciplinar.

Caso a ocorrência seja grave ou reincidente, encaminhar para instância superior.
Aplicar a sanção cabível dentro de sua competência.

# 7. Casos de Usos
## 7.1 Diagrama de Casos de Usos
<img src="https://github.com/ErickAlvessB/indisciplina-ifpi/blob/a7c88a7cbb2a623d954187a1ac14d45588836033/gerenciamentoindisciplinas.drawio.png" alt ="Diagrama de Casos de Uso para o sistema de gerenciamento de indisciplinas">

## 7.2 Diagrama de Classes
<img src="https://github.com/ErickAlvessB/indisciplina-ifpi/blob/bf6a51a21e7e125446bb71eabdb192a9acf906aa/DiagramadeClasses.drawio.png" alt ="Diagrama de classes para o sistema de gerenciamento de indisciplinas">

# 8. Restrições
## 8.1 Restrições de Design
### 8.1.1 Interface Responsiva:
O sistema deve ser projetado para uso prioritário em desktop, mas com responsividade mínima que permita consultas básicas em dispositivos móveis via navegador.

### 8.1.2 Padronização Visual:
A interface deve seguir padrões de design consistentes com os sistemas institucionais do IFPI e com o estilo visual do SUAP, garantindo coerência entre plataformas.


### 8.1.3 Níveis de Acesso Definidos:
A arquitetura do sistema deve contemplar diferentes perfis de usuário (Professores, Coordenadores, Pais, Alunos, Secretários), limitando funções e telas com base em permissões previamente definidas.

## 8.2 Restrições de Segurança
### 8.2.1 Autenticação via SUAP (Obrigatória)
Todos os servidores (docentes, coordenadores, técnicos) devem acessar o sistema obrigatoriamente com suas credenciais institucionais do SUAP.

### 8.2.2 Controle de Permissões:
Deve haver rigoroso controle de acesso baseado no perfil do usuário, garantindo que pais e alunos visualizem apenas seus próprios dados e que apenas docentes e coordenadores possam registrar ou editar ocorrências.

### 8.2.3 Proteção de Dados Sensíveis:
As informações disciplinares dos alunos devem ser protegidas por mecanismos adequados de criptografia e boas práticas de segurança, em conformidade com a LGPD.
## 8.3 Restrições de Metodologia (Processos e Ferramentas)
### 8.3.1 Documentação Formal:
O projeto deve registrar requisitos, casos de uso, diagramas e decisões técnicas em documentação oficial, seguindo o formato institucional.