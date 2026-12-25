# Repor definições

Se um painel desapareceu, abra-o primeiro na ribbon ou [restaurar no workspace](../user_interface/workspace.md). Uma reinicialização completa afetará outras configurações também.

1. Pare os testes históricos e desconecte-se do mercado. Feche o Designer e faça uma cópia da [pasta de configurações](settings_directory.md).
2. Abra o Designer novamente. Em **Geral**, abra o menu ao lado de **Configurações** e escolha **Redefinir configurações**.
3. Selecione **Não** para manter a disposição. **Sim** redefine as configurações e reinicia o Designer.

![Confirmação da redefinição com o nome do arquivo](../../../images/designer-reset-dialog.png)

Na versão Avalonia, o reset afeta o `settings.json`, as configurações da plataforma e o registro de eventos. A posição da janela, a composição das abas abertas e os estados dos gráficos podem mudar. As configurações de reconexão podem precisar ser reconfiguradas. Estratégias salvas, elementos personalizados, indicadores, referência de instrumento e arquivos de histórico permanecem no perfil. Um workspace vazio após o reinício não significa perda de diagramas. Abra **Esquemas → Teste histórico** e selecione a linha desejada.

## Como restaurar seu layout

Feche o Designer, salve a nova versão do `settings.json` separadamente, e restaure o arquivo anterior a partir de uma cópia desse perfil. Ao fazê-lo, outros ajustes do arquivo também serão restaurados. Antes de reiniciar, considere as configurações de conexão automática. Verifique o documento ativo, as larguras dos painéis, o caminho para o histórico e o estado de conexão.
