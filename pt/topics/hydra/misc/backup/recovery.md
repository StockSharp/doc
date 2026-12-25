# Recuperação

Pode restaurar os dados do armazenamento de duas formas:

- Descarregar os objetos armazenados a partir da consola da AWS. Para o fazer, clique com o botão direito do rato no objeto e selecione **Descarregar** no menu de contexto.![Transferência AWS S3](../../../../images/amazon-s3-download-backup.png)

  > [!TIP]
  > Este método permite descarregar apenas um objeto (ficheiro) de cada vez.
- Utilizar a aplicação gratuita [S3 Browser](https://s3browser.com/) para descarregar os dados.

## Verifique em um diretório separado

1. Restaurar arquivos em uma pasta vazia enquanto preserva a estrutura de diretórios. Comparar tamanhos e somas de verificação com a cópia.
2. Especifique esta pasta como um disco separado. Se não houver perfil de instrumento no novo perfil, execute [sincronização](../synchronization.md).
3. No painel de velas, selecione o local dos dados restaurados, o formato dos dados e o intervalo das velas. Confira as duas datas. Ordene os horários em ordem crescente e decrescente para comparar a primeira e a última vela com as originais.

Dois dias completos de velas de cinco minutos sem interrupções devem conter 576 horários de abertura distintos. Compare os limites no mesmo fuso horário. Após a verificação, volte a selecionar a unidade habitual.
