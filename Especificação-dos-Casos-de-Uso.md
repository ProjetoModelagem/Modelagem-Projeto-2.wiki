# Gerenciar Usuários

**Função:** Permitir que o Usuário Master gerencie os usuários do sistema, incluindo adição, edição, remoção e definição de níveis de autorização.

**Atores:** Usuário Master

**Pré-condição:** O Usuário Master está autenticado no sistema.

**Pós-condição:** Os usuários são gerenciados conforme as permissões estabelecidas.

## Fluxo Principal

1. O Usuário Master acessa a opção "Gerenciar Usuários".
2. O Usuário Master seleciona a ação desejada (adicionar, editar ou remover).
3. O sistema exibe as opções de gerenciamento.
4. O Usuário Master preenche ou modifica as informações necessárias.
5. O sistema valida as informações.
6. O sistema salva as mudanças e registra a ação em logs.
7. O sistema informa que a operação foi realizada com sucesso.

## Fluxo Alternativo

**A1: Se o Usuário Master optar por cancelar a operação:**

1. O Usuário Master cancela a ação.
2. O sistema não realiza alterações e retorna à tela inicial.

## Fluxo de Exceção

**E1: Se as informações fornecidas forem inválidas:**

1. O sistema exibe uma mensagem de erro indicando o problema.
2. O Usuário Master corrige as informações e tenta novamente.

# Controlar Nível de Autorização

**Função:** Permitir que o Usuário Master defina as permissões de cada usuário no sistema.

**Atores:** Usuário Master

**Pré-condição:** O Usuário Master está autenticado no sistema.

**Pós-condição:** Os níveis de autorização dos usuários são atualizados conforme necessário.

## Fluxo Principal

1. O Usuário Master acessa a opção "Controlar Nível de Autorização".
2. O sistema exibe a lista de usuários e seus níveis de permissão.
3. O Usuário Master seleciona um usuário e define ou modifica as permissões.
4. O sistema salva as alterações.
5. O sistema registra a ação em logs.
6. O sistema informa que o nível de autorização foi atualizado com sucesso.

## Fluxo Alternativo

**A1: Se o Usuário Master cancelar a operação:**

1. O Usuário Master cancela a ação.
2. O sistema não realiza alterações e retorna à tela anterior.

## Fluxo de Exceção

**E1: Se o nível de autorização for inválido:**

1. O sistema exibe uma mensagem de erro.
2. O Usuário Master corrige as permissões e tenta novamente.


# Registrar Ações

**Função:** Registrar todas as ações realizadas pelos usuários em logs auditáveis.

**Atores:** Sistema

**Pré-condição:** O usuário realiza uma ação no sistema.

**Pós-condição:** A ação é registrada para fins de auditoria.

## Fluxo Principal

1. O usuário realiza uma ação no sistema.
2. O sistema captura os detalhes da ação (data, hora, usuário, tipo de ação).
3. O sistema salva as informações no log de auditoria.
4. O sistema continua a execução normal.

## Fluxo Alternativo

**A1: Se o log estiver indisponível temporariamente:**

1. O sistema armazena a ação em uma fila temporária.
2. Assim que o log estiver disponível, o sistema salva as ações pendentes.

## Fluxo de Exceção

**E1: Se ocorrer um erro ao salvar no log:**

1. O sistema notifica o administrador sobre a falha.
2. O sistema tenta novamente salvar a ação após um tempo definido.

# Autenticar Usuário

**Função:** Permitir que o usuário se autentique no sistema para acessar suas funcionalidades autorizadas.

**Atores:** Usuário, Usuário Master

**Pré-condição:** O usuário acessa a tela de login.

**Pós-condição:** O usuário é autenticado ou o acesso é negado.

## Fluxo Principal

1. O usuário acessa a tela de login.
2. O usuário insere suas credenciais (usuário e senha).
3. O sistema valida as credenciais.
4. Se as credenciais forem válidas, o usuário é autenticado.
5. O sistema registra o login no log.
6. O usuário ganha acesso às funcionalidades conforme seu nível de autorização.

## Fluxo Alternativo

**A1: Se o usuário esquecer as credenciais:**

1. O usuário seleciona a opção "Recuperar Senha".
2. O sistema orienta o usuário no processo de recuperação.

## Fluxo de Exceção

**E1: Se as credenciais forem inválidas:**

1. O sistema exibe uma mensagem de erro.
2. O usuário pode tentar novamente ou recuperar suas credenciais.

# Gerenciar e Operar Elevadores

**Função:** Permitir que os usuários interajam e configurem os elevadores, incluindo chamadas, configuração de andares, controle de acesso VIP, exibição de informações e monitoramento de carga.

**Atores:** Usuário, Usuário Master, Operador

**Pré-condição:** O usuário deve estar autenticado (para configurações) ou ter acesso à botoeira externa.

**Pós-condição:** Os elevadores operam de acordo com as ações ou configurações realizadas.

## Fluxo Principal

1. **Chamar Elevador**: O usuário utiliza a botoeira externa para chamar o elevador e seleciona o andar desejado.
2. **Configurar Elevadores por Andar**: O Usuário Master ou Operador acessa a configuração para definir quais andares cada elevador deve atender.
3. **Acesso VIP**: O usuário, ao selecionar um andar VIP, passa por autenticação para ter o acesso autorizado.
4. **Exibir Informações no Display**: O elevador atualiza o display com o andar atual e os próximos destinos.
5. **Monitorar Capacidade de Carga**: O elevador verifica a carga em tempo real, emitindo alertas se a capacidade for excedida, e mantém as portas abertas até que a situação seja normalizada.

## Fluxo Alternativo

**A1: Se todos os elevadores estiverem ocupados:**  
- O sistema coloca a solicitação em uma fila de espera.

**A2: Se o usuário não for autorizado a acessar um andar VIP:**  
- O sistema exibe uma mensagem de acesso negado.

**A3: Se o display estiver inoperante:**  
- O sistema registra a falha e notifica a manutenção.

## Fluxo de Exceção

**E1: Se a botoeira ou configuração falhar:**  
- O sistema exibe um erro, e o usuário deve tentar novamente ou contatar o suporte.

**E2: Se o sensor de carga falhar:**  
- O sistema para o elevador no andar mais próximo e notifica a manutenção.

# Gerenciar Emergências

**Função:** Executar procedimentos de segurança para proteger os passageiros em caso de incêndio ou outras emergências.

**Atores:** Sistema

**Pré-condição:** Uma situação de emergência (como incêndio) é detectada.

**Pós-condição:** Os passageiros são evacuados com segurança, e os elevadores permanecem inoperantes até que a situação seja resolvida.

## Fluxo Principal

1. **Procedimento de Incêndio**: Todos os elevadores se dirigem ao térreo e abrem as portas para evacuação.
2. **Procedimento em Outras Emergências**: O elevador para no andar mais próximo e abre as portas, permitindo a evacuação dos passageiros.

## Fluxo Alternativo

**A1: Se um elevador estiver vazio durante o procedimento de incêndio:**  
- O elevador vai diretamente ao térreo.

**A2: Se o andar mais próximo não estiver seguro durante outras emergências:**  
- O sistema procura o próximo andar mais seguro.

## Fluxo de Exceção

**E1: Se um elevador não puder se mover devido a falha mecânica:**  
- O sistema notifica os passageiros e a equipe de emergência, aguardando assistência manual.

