# Definições

O [Hydra](../../hydra.md) pode fornecer os dados armazenados a vários aplicativos. Por exemplo, no [Designer](../../designer.md), [conecte um armazenamento remoto](../../designer/market_data_storage/getting_started.md) para testar uma estratégia com o histórico do Hydra. Para desenvolver seu próprio cliente, consulte a [API](../../api.md) e a [conexão via FIX](fix_fast_connectivity.md).

Abra **Servidor → Configurações de rede**. Antes de iniciar o servidor pela primeira vez, escolha o protocolo e a forma de acesso.

![Servidor → Configurações de rede](../../../images/hydra-server-menu.png)

Em **Geral**, configure **Protocolo** e **Autorização**. A imagem mostra SBE com acesso anônimo. Para gerenciar suas próprias contas, escolha **Personalizado**. O grupo **Autorização** contém as opções de armazenamento dos usuários.

![Configurações básicas do servidor com protocolo e autorização](../../../images/hydra-server.png)

Abra **Configurações avançadas** e expanda o grupo do protocolo escolhido, SBE ou FIX, para definir o endereço e os parâmetros da sessão. Confira o diretório de dados e o formato de armazenamento. Selecione uma linha para ver a descrição abaixo da tabela.

## Limites por solicitação

**Limites** define o número máximo de registros por solicitação. Com um limite de 1.000 velas, uma solicitação de 1.500 retorna no máximo 1.000. Solicite o próximo trecho do histórico separadamente. O limite de **Ticks** também se aplica ao Level 1. O limite de instrumentos determina quantos resultados uma única pesquisa pode retornar.

![Limites por solicitação e descrição da linha de instrumentos selecionada](../../../images/hydra-server-limits.png)

## Usuários

Clique em **OK** e ative **Servidor → Modo de servidor**. Quando o servidor estiver em execução com autorização por contas, abra **Servidor → Usuários**.

![Usuários](../../../images/hydra-users.png)

No lado esquerdo da janela está a lista de utilizadores: **Adicionar** cria um novo, **Excluir** remove o selecionado e **Salvar** grava as alterações. À direita estão o e-mail e a palavra-passe do utilizador selecionado, os endereços a partir dos quais pode ligar-se e os seus direitos: cada um é assinalado com uma caixa, e **Selecionar tudo** e **Desmarcar todos** assinalam ou desmarcam todos de uma só vez.

Com o servidor em execução, **Servidor → Assinaturas** mostra os dados solicitados por cada cliente conectado.
