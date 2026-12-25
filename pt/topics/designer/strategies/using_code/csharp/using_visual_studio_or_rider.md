# Trabalhando em um editor externo

Você pode desenvolver uma estratégia no Visual Studio, Rider ou Visual Studio Code. Escolha o método de propagação de alterações para o Designer.

- **Arquivo original.** Selecione **Comum → Importar → Estratégia** e abra o arquivo `.cs`. O Designer salvará uma cópia própria. A compilação do projeto externo não atualizará automaticamente essa cópia.
- **Construir.** [Importar a DLL](../../using_dll.md) e selecionar o tipo desejado. Para reconstruir, pare o cálculo, atualize o arquivo no mesmo caminho e verifique seus parâmetros no [painel da DLL](../../using_dll/dll_panel.md).

## Compare duas versões

Na primeira versão, defina o livro de ofertas de origem como `Book A`. Altere a linha no editor externo para `Book B` e reconstrua o projeto. No fonte já importado, o primeiro nome permanecerá. Importe o fonte modificado separadamente e renomeie a nova carta. Alternando entre eles, verifique o nome da origem e os preços idênticos em um único retrato.

Verifique a versão do .NET de destino e as referências do projeto em relação às assemblies instaladas. Caso ocorra um erro de compilação `CS0012`, verifique o nome da dependência faltante na mensagem do compilador. Neste exemplo, o projeto exige uma referência a `StockSharp.Reporting.dll`.

![Dois nomes da fonte do livro de ofertas no editor externo](../../../../../images/designer-external-editor.png)
