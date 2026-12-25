# Cópia de segurança

O [S#](../../api.md) fornece funcionalidade para cópia de segurança dos dados descarregados para o armazenamento na nuvem [Amazon Web Services (AWS)](https://aws.amazon.com/s3/).

Para fins de cópia de segurança, é necessário criar e configurar uma conta na AWS e depois criar e configurar a "tarefa de cópia de segurança".

## O que incluir em um backup

Esclareça o que precisa ser restaurado. Para transferir dois dias de dados de vela, preserve a estrutura de diretórios a partir da pasta raiz de dados até as pastas correspondentes a cada data. Arquivos com o mesmo nome de dias diferentes não devem ser combinados em uma única pasta. Registre o código com a bolsa, intervalo, formato, tamanho e checksum para cada arquivo.

As cópias de dados de mercado não transferem automaticamente as configurações de origem e as configurações do ambiente de trabalho. Verifique-as [em uma pasta separada](backup/recovery.md) antes de substituir os arquivos do ambiente de trabalho.

## Conteúdo recomendado

[Configuração](backup/setup.md)

[Definições do Hydra](backup/hydra_settings.md)

[Recuperação](backup/recovery.md)
