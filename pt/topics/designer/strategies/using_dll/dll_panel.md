# Painel DLL

O painel DLL apresenta as metainformações de um assembly .NET:

![Painel DLL](../../../../images/designer-panel-dll-00.png)

No painel, pode ver a hora de modificação do ficheiro, a sua versão e o caminho. A hora de modificação é a forma mais simples de determinar que versão do assembly está a ser usada pelo **Designer**.

Ao recompilar o assembly através de um [programa externo](create_element_and_indicator.md), os metadados serão atualizados automaticamente

## Como diferenciar dois assemblies

O número de versão pode permanecer inalterado durante a recompilação. Verifique o caminho completo, a hora de modificação, o tipo e os atributos a partir do próprio código-fonte, por exemplo, o nome da fonte do livro de ofertas. Se o projeto original produz DLLs em uma pasta diferente, o painel continuará a monitorar o arquivo previamente selecionado. Veja [conexão de assembly](../using_dll.md).
