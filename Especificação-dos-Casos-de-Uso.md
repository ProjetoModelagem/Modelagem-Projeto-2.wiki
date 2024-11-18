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

# Chamar Elevador

**Função:** Permitir que o usuário chame o elevador utilizando a botoeira externa e selecione o andar desejado.

**Atores:** Usuário

**Pré-condição:** A botoeira externa está operacional.

**Pós-condição:** O elevador é alocado e se desloca até o andar solicitado.

## Fluxo Principal

1. O usuário pressiona a botoeira externa para chamar o elevador.
2. O sistema registra a chamada e aloca o elevador mais próximo.
3. O elevador se desloca até o andar e abre as portas.
4. O usuário entra no elevador e seleciona o andar desejado.
5. O elevador fecha as portas e se desloca ao destino.

## Fluxo Alternativo

**A1: Se todos os elevadores estiverem ocupados:**

1. O sistema coloca a solicitação em uma fila de espera.
2. O elevador atende a solicitação assim que estiver disponível.

## Fluxo de Exceção

**E1: Se a botoeira estiver inoperante:**

1. O sistema exibe uma mensagem de erro na botoeira.
2. O usuário deve procurar outra botoeira ou contatar o suporte.

# Configurar Elevadores por Andar

**Função:** Permitir que o Usuário Master ou Operador configure quais andares cada elevador deve atender.

**Atores:** Usuário Master, Operador

**Pré-condição:** O usuário está autenticado com permissões adequadas.

**Pós-condição:** As configurações são atualizadas no sistema.

## Fluxo Principal

1. O usuário acessa a opção "Configurar Elevadores".
2. O sistema exibe a lista de elevadores e suas configurações atuais.
3. O usuário seleciona o elevador e define ou modifica os andares atendidos.
4. O sistema valida as novas configurações.
5. O sistema salva as configurações e informa o usuário.

## Fluxo Alternativo

**A1: Se o usuário cancelar a configuração:**

1. O sistema descarta as alterações e retorna à tela anterior.

## Fluxo de Exceção

**E1: Se as configurações forem inválidas:**

1. O sistema exibe uma mensagem de erro indicando o problema.
2. O usuário corrige as configurações e tenta novamente.

# Acesso VIP

**Função:** Autorizar o acesso a andares VIP mediante autenticação especial.

**Atores:** Usuário

**Pré-condição:** O usuário está dentro do elevador e deseja acessar um andar VIP.

**Pós-condição:** O usuário é autorizado ou o acesso é negado.

## Fluxo Principal

1. O usuário seleciona o andar VIP no painel do elevador.
2. O sistema solicita autenticação adicional.
3. O usuário realiza a autenticação.
4. Se autorizado, o elevador adiciona o andar VIP ao destino.
5. O elevador se desloca até o andar VIP e abre as portas.

## Fluxo Alternativo

**A1: Se o usuário não for autorizado:**

1. O sistema exibe uma mensagem de acesso negado.
2. O usuário pode selecionar outro andar ou cancelar.

## Fluxo de Exceção

**E1: Se a autenticação falhar:**

1. O sistema solicita que o usuário tente novamente.
2. Se a falha persistir, o acesso é negado.

# Exibir Informações no Display

**Função:** Exibir o andar atual e as próximas paradas no display interno do elevador.

**Atores:** Elevador

**Pré-condição:** O elevador está operando normalmente.

**Pós-condição:** As informações são exibidas corretamente.

## Fluxo Principal

1. O elevador atualiza o display com o andar atual.
2. O elevador exibe as próximas paradas conforme os destinos selecionados.
3. O display é atualizado conforme o elevador se move.

## Fluxo Alternativo

**A1: Se o display estiver inoperante:**

1. O sistema registra a falha e notifica a manutenção.
2. O elevador continua operando sem exibir as informações.

## Fluxo de Exceção

**E1: Se ocorrer um erro ao atualizar o display:**

1. O sistema tenta atualizar novamente.
2. Se a falha persistir, o sistema notifica a equipe de suporte.


# Executar Procedimento de Incêndio

**Função:** Direcionar todos os elevadores ao térreo e abrir as portas em caso de incêndio.

**Atores:** Sistema

**Pré-condição:** Uma situação de incêndio foi identificada.

**Pós-condição:** Todos os elevadores estão no térreo com as portas abertas.

## Fluxo Principal

1. O sistema identifica a situação de incêndio.
2. O sistema envia um comando para todos os elevadores.
3. Cada elevador interrompe suas operações normais.
4. Os elevadores se dirigem ao térreo.
5. As portas dos elevadores se abrem para evacuação.

## Fluxo Alternativo

**A1: Se um elevador estiver vazio:** 

1. O elevador vai diretamente ao térreo e abre as portas.

## Fluxo de Exceção

**E1: Se um elevador não puder se mover:**

1. O sistema notifica os ocupantes sobre a falha.
2. O sistema alerta a equipe de emergência sobre a localização do elevador.

# Executar Procedimento em Outras Emergências

**Função:** Levar o elevador ao andar mais próximo e abrir as portas em outras situações de emergência.

**Atores:** Sistema

**Pré-condição:** Uma situação de emergência foi detectada.

**Pós-condição:** Os passageiros são evacuados com segurança.

## Fluxo Principal

1. O sistema identifica uma situação de emergência.
2. O elevador para no andar mais próximo.
3. O elevador abre as portas para evacuação.
4. Após a saída dos passageiros, o elevador permanece inoperante.

## Fluxo Alternativo

**A1: Se o andar mais próximo não estiver seguro:**

1. O sistema procura o próximo andar mais seguro.
2. O elevador abre as portas nesse andar.

## Fluxo de Exceção

**E1: Se o elevador não puder se mover:**

1. O sistema notifica os passageiros e a equipe de emergência.
2. O sistema aguarda assistência manual.

# Monitorar Capacidade de Carga

**Função:** Monitorar a carga do elevador e emitir um alerta se a capacidade for excedida.

**Atores:** Elevador

**Pré-condição:** O elevador está parado e permite a entrada de usuários.

**Pós-condição:** O elevador só opera se a carga estiver dentro do limite permitido.

## Fluxo Principal

1. O sistema monitora a carga em tempo real.
2. Se a carga exceder o limite, o elevador emite um aviso sonoro e visual.
3. O elevador mantém as portas abertas até que a carga seja reduzida.
4. Quando a carga está dentro do limite, o elevador fecha as portas e opera normalmente.

## Fluxo Alternativo

**A1: Se os usuários não reduzirem a carga:**

1. O elevador continua emitindo o aviso.
2. O sistema pode notificar a equipe de suporte.

## Fluxo de Exceção

**E1: Se o sensor de carga falhar:**

1. O sistema para o elevador no andar mais próximo.
2. O sistema notifica a equipe de manutenção.
