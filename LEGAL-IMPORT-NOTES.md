## Importação do LEONIX — exceção de licença para bcpack-tables.bin

Obrigado pela revisão jurídica. Vamos prosseguir com a importação do código GPL-3.0-or-later, mas **não publique nem copie** o arquivo:

`crates/victory-formats/src/bcpack-tables.bin`

O arquivo é expressamente identificado em `docs/asset-policy.md` como exceção não coberta pela licença do repositório. Não presuma que GPL-3.0-or-later autoriza sua redistribuição.

### Diretrizes obrigatórias

1. Preserve o repositório Dark-Victory original, sem alterações.
2. Importe para `tuttideli/leonix` somente os arquivos cujo direito de redistribuição esteja esclarecido pela licença GPL-3.0-or-later ou por licença própria compatível.
3. Exclua `crates/victory-formats/src/bcpack-tables.bin` da cópia publicada e de qualquer histórico Git que venha a ser enviado ao LEONIX. Não basta apagá-lo em um commit posterior se ele já tiver sido comitado: nesse caso, reescreva o histórico da cópia antes do push.
4. Preserve `LICENSE`, avisos de copyright, atribuições e documentação de origem, incluindo `docs/asset-policy.md`.
5. Não copie ativos do jogo, executáveis, dumps, capturas ou outros materiais proprietários.
6. Não tente reconstruir, extrair, decompilar ou derivar as tabelas excluídas.
7. Antes de publicar, faça uma auditoria de arquivos binários e de terceiros para detectar outras exceções de licença.
8. Não invente uma implementação substituta nem altere silenciosamente o comportamento do decoder BCPack.

### Como tratar a dependência excluída

Investigue no código e na documentação se existe um mecanismo legítimo para o usuário fornecer o arquivo separadamente, ou uma dependência externa cuja licença permita seu uso. Se existir, implemente uma verificação de pré-requisito clara, instruções de instalação e mensagem de erro informativa, sem embutir ou redistribuir o arquivo.

Se o projeto não puder compilar ou executar sem esse arquivo, informe precisamente essa limitação. Não declare o LEONIX compilável/funcional até que haja uma solução legal e tecnicamente válida.

### Publicação no GitHub

Destino: https://github.com/tuttideli/leonix.git

Faça a importação em uma branch de trabalho, valide o conteúdo e o histórico antes de atualizar a branch principal. Publique apenas depois de confirmar que o arquivo excluído não aparece em nenhum commit alcançável no histórico enviado.

### Resultado esperado

Quero o LEONIX baseado no código-fonte permitido do Dark-Victory, com a origem e os créditos preservados, mas sem redistribuir `bcpack-tables.bin` nem qualquer material sem direitos de redistribuição confirmados.

Primeiro entregue um relatório com:
- arquivos incluídos;
- arquivos excluídos e motivo;
- auditoria de licença;
- impacto técnico da ausência de `bcpack-tables.bin`;
- estratégia legal e verificável para atender essa dependência;
- resultado de build/testes, distinguindo o que passou e o que ficou bloqueado.

Não faça push de conteúdo cuja licença esteja incerta.