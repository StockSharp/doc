# Recuperação de perfil e dados manuais

## Onde os arquivos são armazenados?

A versão Avalonia armazena normalmente o perfil em **Documentos → StockSharp → DesignerAvalonia**. A versão WPF utiliza **Documentos → StockSharp → Designer**. Se os pastas Avalonia não existirem, o programa pode migrar os dados do perfil existente de WPF ao iniciar. O programa e o perfil estão localizados em diretórios diferentes. Para [atualização](../update_to_the_new_version.md), use o Instalador.

| Arquivo ou pasta | Finalidade |
|---|---|
| `Backtest`, `Live`, `Remote`, `Optimization` | Configurações para testes históricos, negociação em tempo real, execuções remotas e otimização |
| `Custom`, `Indicator` | Elementos e indicadores personalizados |
| `settings.json` | Layout, configurações da aplicação e conexões |
| `platform_config.json`, `logManager.json` | Configurações da plataforma e registros de eventos |
| `Logs` | Arquivos de registro quando escritos nessa pasta |
| `exchange.csv`, `exchangeboard.csv`, `security.csv` | Bolsas, locais de negociação e instrumentos |
| `portfolio.csv`, `position.csv` | Dados de portfólio e posição quando utilizam esses arquivos |
| `Storage` | Histórico local, se este for o diretório de armazenamento selecionado |

## Restaurar uma configuração

Para corrigir a etiqueta, basta editar a [descrição na tabela](../user_interface/schemas.md). Se a carta em si estiver corrompida, será necessário uma cópia salva dela.

1. Cálculos de parada, desconexão da negociação e encerramento do Designer. Salve o perfil atual inteiro em um local seguro. Se o histórico for armazenado separadamente, anote seu caminho.
2. Compare o arquivo no `Backtest` com sua cópia de segurança. Verifique o `Id` externo, a `Description` e o nome do diagrama. O identificador da composição aninhada e o identificador de configuração servem a finalidades diferentes.
3. Verifique as diferenças. Ao substituir o arquivo inteiro, os parâmetros anteriores, as conexões e o código-fonte serão restaurados. Se forem necessários na forma atual, salve as duas versões separadamente.
4. Restaurar apenas o arquivo necessário sob o seu nome original. Após iniciar, verifique o nome e as propriedades da estratégia, as linhas adjacentes e a disponibilidade do histórico.

![Nome do esquema e identificador da composição no arquivo de configuração](../../../images/designer-configuration-identity.png)

Na versão de avaliação, a descrição especificava um volume de 25, enquanto o valor real da variável era 1. Após restaurar um cartão de um arquivo de arquivamento, ambos os valores coincidiram. As configurações do workspace não foram substituídas nesse processo. Para passar uma estratégia para outra pessoa, use [exportação](../export_import/export.md). Não compartilhe o perfil com dados de conexão.
