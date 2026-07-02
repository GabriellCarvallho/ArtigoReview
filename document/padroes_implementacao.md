# Documentação Técnica dos Padrões Utilizados

Este documento complementa o `README.md` principal do projeto **PaperFlow**. Enquanto o README da raiz deve apresentar a visão geral do sistema, requisitos, arquitetura e instruções de execução, este arquivo detalha tecnicamente **quais padrões foram utilizados, onde aparecem no código, qual problema resolvem e por que foram escolhidos**.

> Observação: alguns itens abaixo são padrões GoF clássicos, como Strategy, Command, Observer, Factory, Builder e State. Outros, como Gateway e UseCase, são padrões arquiteturais usados para manter a separação entre domínio, aplicação, infraestrutura e interface.

---

## 1. Visão geral dos padrões

| Padrão | Tipo | Onde aparece no projeto | Objetivo principal |
|---|---|---|---|
| Strategy | GoF comportamental | Distribuição automática de artigos | Permitir trocar a regra de seleção de revisores sem alterar o caso de uso |
| Command | GoF comportamental | Registro de auditoria das ações | Encapsular ações executáveis e registrar auditoria em arquivo |
| Observer | GoF comportamental | Notificação aos autores após conclusão das revisões | Avisar automaticamente interessados quando a decisão de um artigo for concluída |
| Gateway | Arquitetural | Acesso a usuários, artigos, revisões, e-mail e auditoria | Isolar a aplicação das implementações de infraestrutura |
| UseCase | Arquitetural | Regras de negócio dos requisitos funcionais | Concentrar cada fluxo de negócio em uma classe específica |
| Factory | GoF criacional / Factory simples | Criação de usuários e templates de e-mail | Centralizar a criação de objetos que variam conforme o contexto |
| Builder | GoF criacional | Criação de mensagens de e-mail e gateway Jakarta Mail | Facilitar a criação de objetos com vários dados de configuração |
| State | GoF comportamental | Controle de status dos artigos | Controlar transições válidas entre estados do artigo |

---

## 2. Strategy

### Onde foi utilizado

O padrão **Strategy** foi utilizado na distribuição automática de artigos para revisores.

Principais classes:

```text
application/strategy/distribution/PaperDistributionStrategy.java
application/strategy/distribution/CompatibilityDistributionStrategy.java
application/usecase/distribute/DistributePapersUseCase.java
```

### Como funciona

A interface `PaperDistributionStrategy` define o contrato para qualquer estratégia de escolha de revisores:

```java
List<Researcher> selectReviewers(Paper paper, List<Researcher> reviewers, int reviewerLimit);
```

A implementação atual é `CompatibilityDistributionStrategy`, responsável por selecionar revisores considerando:

- conflito de autoria;
- conflito com coautores;
- compatibilidade entre áreas temáticas do artigo e áreas de expertise do revisor;
- limite de revisores por artigo.

No `DistributePapersUseCase`, a estratégia é recebida por composição:

```java
private PaperDistributionStrategy distributionStrategy;
```

Assim, o caso de uso não precisa saber exatamente como os revisores são escolhidos. Ele apenas solicita à estratégia atual que selecione os revisores.

### Objetivo

O objetivo foi separar a regra de distribuição do fluxo principal do caso de uso. A distribuição pode mudar no futuro sem obrigar alterações grandes em `DistributePapersUseCase`.

### Por que esse padrão foi escolhido

A distribuição pode evoluir. Por exemplo, futuramente poderiam existir outras estratégias:

```text
- distribuição por menor carga de trabalho;
- distribuição totalmente aleatória;
- distribuição por maior compatibilidade temática;
- distribuição balanceada por área.
```

Com Strategy, essas novas regras podem ser adicionadas como novas classes, mantendo o mesmo contrato.

### Requisito relacionado

```text
RF06 - Distribuição automática dos artigos para revisão
```

---

## 3. Command

### Onde foi utilizado

O padrão **Command** foi utilizado principalmente para o RF10, que registra ações relevantes dos usuários em arquivo.

Principais classes:

```text
application/command/AuditableCommand.java
application/command/SimpleAuditableCommand.java
application/command/CommandExecutor.java
application/gateway/AuditLogGateway.java
infrastructure/gateway/FileAuditLogGateway.java
presentation/console/screen/BaseConsoleScreen.java
```

### Como funciona

A interface `AuditableCommand<T>` representa uma ação executável e auditável:

```java
public interface AuditableCommand<T> {
    T execute();
    String description();
}
```

A classe `SimpleAuditableCommand<T>` recebe uma ação e uma descrição. A ação é executada, e a descrição é usada para registrar a auditoria.

O `CommandExecutor` centraliza a execução:

```java
public <T> T execute(AuditableCommand<T> command) {
    T result = command.execute();
    auditLogGateway.register(command.description());
    return result;
}
```

Na interface de console, as telas chamam o método `executeCommand(...)`, herdado de `BaseConsoleScreen`. Dessa forma, ações como login, cadastro, submissão, distribuição e consulta são executadas e registradas de forma padronizada.

### Objetivo

O objetivo foi evitar que cada tela ou caso de uso escrevesse diretamente no arquivo de auditoria. Em vez disso, a ação é encapsulada como comando, e o executor cuida do registro.

### Por que esse padrão foi escolhido

O RF10 exige registrar várias ações do sistema. Sem Command, o código de auditoria ficaria espalhado em várias telas e fluxos.

Com Command:

```text
Tela executa ação
↓
CommandExecutor executa o comando
↓
AuditLogGateway registra a descrição
↓
FileAuditLogGateway grava em arquivo
```

Isso melhora a organização, reduz repetição e centraliza o comportamento de auditoria.

### Requisito relacionado

```text
RF10 - Registro de auditoria das ações dos usuários
```

O padrão também aparece como apoio em ações de outros requisitos, como:

```text
RF01 - Cadastro/início de evento
RF02 - Cadastro e login de usuários
RF03 - Cadastro de áreas temáticas
RF04 - Inclusão de revisores no comitê
RF05 - Submissão de artigos
RF06 - Distribuição automática
RF07 - Envio de revisão
RF08 - Consulta do dashboard
RF09 - Consulta/envio de notificações
```

---

## 4. Observer

### Onde foi utilizado

O padrão **Observer** foi utilizado no fluxo de notificação ao autor após a conclusão das revisões de um artigo.

Principais classes:

```text
application/observer/PaperReviewObserver.java
application/observer/AuthorNotificationObserver.java
application/observer/publisher/PaperDecisionPublisher.java
application/usecase/review/SubmitReviewUseCase.java
```

### Como funciona

A interface `PaperReviewObserver` define o contrato dos observadores:

```java
void update(Paper paper, List<ReviewAssignment> assignments);
```

O `PaperDecisionPublisher` mantém uma lista de observadores e publica o evento quando a decisão do artigo é concluída.

No `SubmitReviewUseCase`, após o envio de uma revisão, o sistema verifica se todas as revisões daquele artigo foram concluídas. Quando há pelo menos duas revisões finalizadas, o artigo é marcado como aceito ou rejeitado. Depois disso, o publisher notifica os observadores:

```java
publisher.publish(paper, assignments);
```

O observador principal é `AuthorNotificationObserver`, que cria o e-mail correspondente e envia a mensagem ao autor por meio do `EmailGateway`.

### Objetivo

O objetivo foi desacoplar a conclusão da revisão do envio de e-mail. O `SubmitReviewUseCase` decide o resultado do artigo, mas não precisa conhecer os detalhes de envio de notificação.

### Por que esse padrão foi escolhido

O envio de notificação é uma consequência da conclusão do ciclo de revisão. O Observer é adequado porque permite que o sistema reaja automaticamente quando um evento importante acontece.

Além disso, novos observadores poderiam ser adicionados futuramente, por exemplo:

```text
- observador para registrar log específico de decisão;
- observador para atualizar painel administrativo;
- observador para enviar notificação para coordenadores.
```

Esses novos comportamentos poderiam ser incluídos sem alterar diretamente o caso de uso de revisão.

### Requisito relacionado

```text
RF09 - Notificação aos autores
```

Também se relaciona com:

```text
RF07 - Conclusão de revisão
```

---

## 5. Gateway

### Onde foi utilizado

O padrão arquitetural **Gateway** foi usado para isolar a aplicação das implementações concretas de infraestrutura.

Interfaces principais:

```text
application/gateway/UserGateway.java
application/gateway/PaperGateway.java
application/gateway/ReviewAssignmentGateway.java
application/gateway/EmailGateway.java
application/gateway/AuditLogGateway.java
```

Implementações principais:

```text
infrastructure/gateway/InMemoryUserGateway.java
infrastructure/gateway/InMemoryPaperGateway.java
infrastructure/gateway/InMemoryReviewAssignmentGateway.java
infrastructure/gateway/InMemoryEmailGateway.java
infrastructure/gateway/JakartaMailGateway.java
infrastructure/gateway/FileAuditLogGateway.java
```

### Como funciona

Os casos de uso dependem das interfaces da camada `application`, não das classes concretas de infraestrutura.

Exemplo:

```java
private final UserGateway userGateway;
```

O `RegisterUserUseCase`, por exemplo, usa `UserGateway` para salvar e buscar usuários. Ele não sabe se os dados estão em memória, em arquivo, em banco ou em outro serviço.

### Objetivo

O objetivo foi reduzir acoplamento. A regra de negócio fica protegida de detalhes técnicos.

### Por que esse padrão foi escolhido

Durante o projeto, a persistência mudou. Primeiro existia a ideia de banco, depois a equipe optou por dados em memória. Como os casos de uso dependem de interfaces, essa mudança fica mais simples.

O mesmo vale para e-mail e auditoria:

```text
EmailGateway → pode usar InMemoryEmailGateway ou JakartaMailGateway
AuditLogGateway → pode usar FileAuditLogGateway
PaperGateway → pode usar InMemoryPaperGateway
```

Assim, o sistema fica mais fácil de testar, modificar e executar.

### Requisitos relacionados

O Gateway aparece em praticamente todos os requisitos:

```text
RF02 - usuários
RF05 - artigos
RF06/RF07 - atribuições de revisão
RF09 - e-mail
RF10 - auditoria
```

---

## 6. UseCase

### Onde foi utilizado

O padrão arquitetural **UseCase** foi usado para representar cada fluxo de negócio da aplicação.

Principais classes:

```text
application/usecase/user/RegisterUserUseCase.java
application/usecase/user/LoginUserUseCase.java
application/usecase/user/FindUserByEmailUseCase.java
application/usecase/user/SeedMockDataUseCase.java
application/usecase/event/CreateEventUseCase.java
application/usecase/event/StartEventUseCase.java
application/usecase/thematic/CreateThematicAreaUseCase.java
application/usecase/committee/AddReviewerUseCase.java
application/usecase/paper/SubmitPaperUseCase.java
application/usecase/paper/ListAuthorPapersUseCase.java
application/usecase/paper/ListEventPapersUseCase.java
application/usecase/distribute/DistributePapersUseCase.java
application/usecase/review/ListReviewerAssignmentsUseCase.java
application/usecase/review/ListEventAssignmentsUseCase.java
application/usecase/review/SubmitReviewUseCase.java
application/usecase/email/SendEmailUseCase.java
```

### Como funciona

Cada caso de uso possui uma responsabilidade específica. Por exemplo:

```text
RegisterUserUseCase → cadastra usuário
CreateEventUseCase → cria evento
CreateThematicAreaUseCase → cadastra área temática
AddReviewerUseCase → adiciona revisor ao comitê
SubmitPaperUseCase → submete artigo
DistributePapersUseCase → distribui artigos
SubmitReviewUseCase → conclui revisão
SendEmailUseCase → envia e-mail
```

As telas não implementam a regra de negócio diretamente. Elas apenas coletam dados do usuário e chamam o caso de uso correspondente.

### Objetivo

O objetivo foi deixar a aplicação organizada em torno dos requisitos funcionais. Cada fluxo importante do sistema possui uma classe própria.

### Por que esse padrão foi escolhido

Esse padrão melhora a separação de responsabilidades:

```text
presentation → interação com o usuário
application/usecase → regras de negócio da aplicação
domain → entidades e regras centrais
infrastructure → armazenamento, e-mail e arquivo
```

Isso facilita manutenção, testes e entendimento do projeto.

### Requisitos relacionados

O padrão UseCase está presente em todos os requisitos funcionais do sistema.

---

## 7. Factory

### Onde foi utilizado

O padrão **Factory** foi utilizado para centralizar a criação de objetos que variam conforme o contexto.

Principais classes:

```text
application/factory/ResearcherFactory.java
application/factory/CoordinatorFactory.java
application/factory/EmailTemplateFactory.java
```

### Como funciona

A `ResearcherFactory` cria usuários pesquisadores comuns:

```java
return new Researcher(username, email, password, institution);
```

A `CoordinatorFactory` cria um pesquisador com perfil de coordenador:

```java
Researcher researcher = new Researcher(username, email, password, institution);
researcher.addProfile(new CoordinatorProfile());
return researcher;
```

Já a `EmailTemplateFactory` escolhe qual template usar conforme o status final do artigo:

```text
Artigo aceito → AcceptedEmailTemplate
Artigo rejeitado → RejectedEmailTemplate
```

### Objetivo

O objetivo foi evitar espalhar a lógica de criação desses objetos em várias partes do sistema.

### Por que esse padrão foi escolhido

A criação de certos objetos possui regras específicas:

```text
- coordenador precisa receber perfil de coordenador;
- pesquisador comum não recebe esse perfil;
- e-mail de aceitação e rejeição usam templates diferentes.
```

Com Factory, essa lógica fica centralizada e mais fácil de alterar.

### Requisitos relacionados

```text
RF02 - Cadastro de usuários
RF09 - Notificação aos autores
```

---

## 8. Builder

### Onde foi utilizado

O padrão **Builder** foi usado na criação de objetos com múltiplos campos ou configurações.

Principais classes:

```text
domain/entity/EmailMessage.java
infrastructure/gateway/JakartaMailGateway.java
```

### Como funciona

A entidade `EmailMessage` possui um builder interno:

```java
EmailMessage.builder()
    .withRecipient(...)
    .withSubject(...)
    .withTemplate(...)
    .build();
```

O `JakartaMailGateway` também possui builder para configurar o envio real de e-mail:

```java
JakartaMailGateway.builder()
    .withHost(...)
    .withPort(...)
    .withUsername(...)
    .withPassword(...)
    .build();
```

### Objetivo

O objetivo foi tornar mais clara e segura a criação de objetos que exigem vários parâmetros.

### Por que esse padrão foi escolhido

Sem Builder, seria necessário usar construtores longos, difíceis de ler e sujeitos a erro de ordem dos parâmetros.

Com Builder, a intenção de cada campo fica explícita:

```text
withRecipient → destinatário
withSubject → assunto
withTemplate → conteúdo do e-mail
withHost → servidor SMTP
withPort → porta SMTP
withUsername → usuário do e-mail
withPassword → senha do e-mail
```

### Requisitos relacionados

```text
RF09 - Notificação aos autores
```

---

## 9. State

### Onde foi utilizado

O padrão **State** foi utilizado para controlar o ciclo de vida dos artigos submetidos.

Principais classes:

```text
domain/state/PaperState.java
domain/state/SubmittedPaperState.java
domain/state/UnderReviewPaperState.java
domain/state/AcceptedPaperState.java
domain/state/RejectedPaperState.java
domain/entity/Paper.java
domain/entity/PaperStatus.java
```

### Como funciona

A entidade `Paper` não guarda apenas um enum simples como estado interno. Ela possui um objeto `PaperState`:

```java
private PaperState state;
```

Quando o artigo é criado, ele começa em:

```java
new SubmittedPaperState();
```

As transições acontecem por métodos do estado:

```text
Submitted → Under Review
Under Review → Accepted
Under Review → Rejected
```

Cada estado controla quais transições são permitidas. Por exemplo, `SubmittedPaperState` permite ir para revisão. Já `UnderReviewPaperState` permite aceitar ou rejeitar.

Estados finais como `AcceptedPaperState` e `RejectedPaperState` não sobrescrevem transições, então usam o comportamento padrão da interface, que lança erro se uma transição inválida for tentada.

### Objetivo

O objetivo foi organizar as mudanças de status do artigo sem espalhar vários `if` ou `switch` pelo sistema.

### Por que esse padrão foi escolhido

O artigo possui um ciclo de vida claro:

```text
Submetido
↓
Em revisão
↓
Aceito ou rejeitado
```

Com State, as regras de transição ficam distribuídas nas classes de estado, tornando o código mais organizado e menos propenso a transições inválidas.

### Requisitos relacionados

```text
RF05 - Submissão de artigos
RF06 - Distribuição automática
RF07 - Conclusão de revisão
RF09 - Notificação aos autores
```

---

## 10. Relação entre requisitos e padrões

| Requisito | Padrões mais relacionados | Explicação |
|---|---|---|
| RF01 - Start do evento | UseCase, Command, Gateway | O evento é criado/iniciado por casos de uso e as ações podem ser auditadas. |
| RF02 - Cadastro de usuários | UseCase, Factory, Gateway, Command | O cadastro usa `RegisterUserUseCase`, cria usuários com factory, salva por gateway e registra auditoria. |
| RF03 - Áreas temáticas | UseCase, Command | O coordenador cadastra áreas pelo caso de uso e a ação é registrada para auditoria. |
| RF04 - Comitê técnico | UseCase, Command, Gateway | O coordenador adiciona revisores ao comitê por caso de uso, usando usuários cadastrados. |
| RF05 - Submissão de artigos | UseCase, Gateway, State, Command | A submissão cria artigo, associa autor/áreas/coautores e inicia o estado `Submitted`. |
| RF06 - Distribuição automática | Strategy, UseCase, Gateway, State, Command | A estratégia escolhe revisores compatíveis e o artigo muda para `Under Review`. |
| RF07 - Conclusão de revisão | UseCase, Gateway, Observer, State, Command | O revisor envia parecer; quando as revisões terminam, o artigo é aceito/rejeitado e notifica observadores. |
| RF08 - Dashboard | UseCase/Gateway, Command | Consulta dados de artigos, revisores e avaliações para acompanhamento. |
| RF09 - Notificação aos autores | Observer, Factory, Builder, Gateway, UseCase | O Observer dispara o envio, a Factory escolhe o template, o Builder cria a mensagem e o Gateway envia. |
| RF10 - Auditoria | Command, Gateway | As ações relevantes são encapsuladas como comandos e registradas em arquivo. |

---

## 11. Como os padrões ajudam na arquitetura

A aplicação foi organizada em camadas:

```text
presentation
    telas de console e interação com usuário

application
    casos de uso, comandos, gateways, estratégias, observadores e fábricas

domain
    entidades, estados, templates e regras centrais

infrastructure
    implementações técnicas: memória, e-mail real e arquivo de auditoria
```

Essa organização permite que cada parte tenha uma responsabilidade clara.

Os padrões ajudam principalmente em três pontos:

1. **Separação de responsabilidades**

   As telas não fazem regra de negócio diretamente. Elas chamam casos de uso.

2. **Baixo acoplamento**

   Os casos de uso dependem de interfaces como `UserGateway`, `PaperGateway` e `EmailGateway`, não das classes concretas.

3. **Facilidade de extensão**

   Novas estratégias de distribuição, novos observadores, novos templates de e-mail ou novas formas de auditoria podem ser adicionados com menos impacto no restante do código.

