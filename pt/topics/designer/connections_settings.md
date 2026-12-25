# Definições de ligações

## Testar a conexão em uma conta de demonstração

Para testar a conexão, abra a aba **Comum**, clique na seta ao lado de **Conectar** e escolha **Configurações de conexão**. Adicione **Binance**, ative **Demonstração** e selecione apenas **Futuros**. Abrir o link da conta de demonstração e ativar o modo demonstração são ações separadas. Uma fonte de dados históricos não pode testar uma conexão de negociação.

Clique em **Verificar** quando os campos estiverem vazios. Abaixo do formulário, serão exibidos os nomes dos parâmetros faltantes. Insira a chave e o segredo especificamente para o ambiente de demonstração e verifique novamente. Salve os parâmetros e clique em **Conectar** separadamente. Verifique o estado no final da janela e a aparência do comando **Desconectar**. É desnecessário executar a estratégia para verificar a conexão.

![Mercado de futuros da Binance selecionado no Designer](../../images/designer-demo-sections.png)

1. Ao clicar na seta junto ao botão **Ligar** ![Designer Barra de ferramentas de acesso rápido 00](../../images/designer-quick-access-toolbar-00.png), aparece o botão **Definições de ligação**:

![Designer Definições de ligação 00](../../images/designer-connection-settings-00.png)

2. Ao clicar no botão **Definições de ligação**, abre-se a janela **Definições de ligação**, que está dividida em 3 áreas:

![Designer Definições de ligação 01](../../images/designer-connection-settings-01.png)

3. Clicar no botão ![Designer Definições de ligação 02](../../images/designer-connection-settings-02.png) ativa a lista pendente de conectores suportados. Os conectores selecionados são apresentados na área n.º 1. O botão ![Designer Definições de ligação 03](../../images/designer-connection-settings-03.png) remove o conector selecionado. Na primeira coluna da área 1, assinale os conectores que pretende iniciar ao clicar em **Ligar** ![Designer Definições de ligação 04](../../images/designer-connection-settings-04.png).

Os campos **Dados de mercado** e **Transações** mostram se o conector suporta dados de mercado e trabalho com ordens.

4. Quando a caixa de seleção **Ligação automática** está selecionada, a ligação é efetuada automaticamente quando o [Designer](../designer.md) é iniciado.

5. A área 2 mostra as definições do conector selecionado. Consulte as opções disponíveis em [Definições dos conectores](connections_settings/connectors_settings.md).

  > [!IMPORTANT]
  > As **Definições avançadas** são necessárias em casos especiais, e a sua alteração não é recomendada.

6. Clique em **Verificar** para testar o conector selecionado. O resultado aparece na parte inferior da janela de definições da ligação.

![Designer Definições de ligação 10](../../images/designer-connection-settings-10.png)

7. A área 3 apresenta os tipos de mensagens que o conector pode receber ou enviar. Assinale as caixas de seleção dos tipos necessários.

![Designer Definições de ligação 11](../../images/designer-connection-settings-11.png)

8. Clicar no botão **Definições de rede** irá abrir a janela **Definições do servidor proxy**:

![Designer Definições de ligação 13](../../images/designer-connection-settings-13.png)

## Conteúdo recomendado

[Painel de estratégias](live_execution/strategies_dashboard.md)
