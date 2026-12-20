# TeleShelf Pro para Android TV

[English](../README.md) · [Русский](ru.md) · Português (Brasil) · [Español (Latinoamérica)](es-419.md)

Os vídeos dos seus canais e grupos no Telegram, organizados na TV:
prateleiras, retomada da reprodução, histórico e lista para assistir mais
tarde. Tudo pelo controle remoto. O TeleShelf usa a API do Telegram e é um
aplicativo independente e não oficial, sem vínculo ou endosso do Telegram.

**Reprodução, feed e sincronização (0.67.4)**

Os vídeos novos não desaparecem mais quando o feed é atualizado. Canais e grupos em que você entra durante a atualização também são incluídos. Se a TV não conseguir ler onde você parou, tente de novo ou volte sem perder sua posição. Desativar a sincronização interrompe o processo em andamento. O TeleShelf evita regravar backups grandes sem alterações nas Mensagens Salvas.

**Remoção de miniaturas ao sair da conta (0.67.3)**

Ao sair da conta, o TeleShelf continua removendo as miniaturas da tela inicial da TV mesmo que não consiga excluir um dos arquivos.

**Atualizações na conexão com o Telegram e nos relatórios de falhas (0.67.2)**

A conexão com o Telegram agora usa a TDLib 1.8.71 e o OpenSSL 3.5.10, que inclui correções de segurança. Os relatórios opcionais de falhas receberam uma correção para uma falha de inicialização que podia se repetir quando as configurações em cache eram inválidas. As bibliotecas que exibem as prateleiras de vídeos na TV e carregam as miniaturas foram atualizadas.

**Ícones distintos no menu (0.67.1)**

As opções de conexão agora têm um ícone de globo, diferente do ícone de configurações.

**Voltar a um canal (0.67.0)**

Os canais e grupos mantêm a ordem na tela inicial. Voltar leva ao vídeo que você abriu ou ao que passou a ocupar o mesmo lugar. Se a opção de ocultar vídeos assistidos esvaziar a fileira, o cartão Mais ainda abre o canal ou grupo.

**Limpeza automática do cache (0.66.7)**

A limpeza automática do cache agora inclui miniaturas, outras mídias baixadas e arquivos descartáveis do aplicativo, não apenas vídeos. A reprodução ativa e os dados da conta continuam protegidos.

**Limite total do cache (0.66.6)**

O limite do cache agora inclui o tamanho total de vídeos e outros arquivos armazenados em cache. As Configurações mostram o uso total em relação ao limite escolhido.

**Inicialização com uma conta salva (0.66.5)**

Corrigimos um erro que às vezes mostrava “Conta indisponível” ao reabrir o TeleShelf com uma conta do Telegram salva.

**Atualizações do app no Android 9 (0.66.4)**

Corrigimos uma falha que podia impedir o TeleShelf de verificar atualizações no Android 9. Se a TV mostrar um erro de verificação, baixe o APK da versão 0.66.4 e instale-o uma vez sobre a versão atual.

**Atualização da reprodução (0.66.3)**

Atualizamos a reprodução de vídeos e a decodificação de áudio AC3, E-AC3 e DTS. Removemos uma biblioteca de compatibilidade de banco de dados sem uso.

**Fotos nos comentários e diagnóstico de atualizações (0.66.1):** Os comentários mostram a foto do perfil do autor quando disponível. Se você compartilhar diagnósticos, falhas de atualização incluem a etapa e o motivo técnico.

**Verificação de acesso em segundo plano e modo de cache (0.66.0):** Com acesso salvo e verificado, o app abre enquanto verifica o Telegram em segundo plano. Se a conexão continuar indisponível, use o modo de cache para navegar pelo conteúdo salvo nesta TV e assistir a vídeos completamente armazenados. Tente conectar-se ao Telegram novamente para voltar à navegação normal.

**Atualizações opcionais (0.65.0):** Verifique em Sobre ou na tela de acesso, baixe uma atualização verificada em primeiro plano e confirme a instalação no Android. Adie o lembrete ou pule uma versão. Se sua TV usa uma versão anterior à 0.65.0, siga a instalação manual abaixo para obter esses controles.

**Atualização de manutenção (0.64.0):** Ferramentas de compilação atualizadas e verificações de compilações e capturas de tela da TV reforçadas.

**Títulos do próximo vídeo (0.63.1):** A prévia do próximo vídeo usa o título completo da publicação, sem cortar palavras ou emojis no limite antigo. Títulos longos quebram em linhas e usam reticências quando necessário.

**Grupos (0.63.0):** Vídeos e mensagens de vídeo dos seus grupos, incluindo fóruns e grupos arquivados, agora aparecem junto aos canais. Pesquise em canais e grupos, veja o número de membros e ações adequadas para grupos. Os vídeos salvos mantêm o nome do grupo. Populares continua limitado aos canais.

**Favoritos** guarda vídeos para assistir novamente. Escolha **Adicionar aos favoritos** no menu de um vídeo, inclusive durante a reprodução, e abra Favoritos abaixo de Assistir mais tarde no painel lateral. Assistir ao vídeo ou limpar o histórico mantém o favorito; Assistir mais tarde continua sendo uma fila separada.

**Progresso de reprodução:** o vídeo é considerado assistido ao chegar a 90% da duração, mesmo se você sair antes do último quadro. Voltar para antes de 90% permite retomar desse ponto; a reprodução automática ainda espera o vídeo terminar.

**Formatos de vídeo não compatíveis:** quando a TV não consegue decodificar o formato de um vídeo, o player explica a limitação e oferece voltar ao início, sem um botão de tentar de novo que não resolveria o problema. Erros que podem ser temporários ainda permitem tentar novamente.

**Configurações:** controles e opções de idioma e teclado mais claros; confirmação da qualidade e do número de vídeos na reprodução automática; e uma janela para escolher o tamanho do cache com o controle deslizante. Cada seção lembra o foco e a rolagem. Ao restaurar vídeos ou canais ocultos, limpar o cache ou enviar diagnósticos, os erros ficam claros e é possível tentar novamente.

**Teclado da busca:** teclado compacto com inglês e mais um layout selecionado: russo, português do Brasil ou espanhol da América Latina. Acentos e Ё têm teclas próprias, e números e símbolos ficam em uma página separada. Em Configurações → Idioma → Idiomas do teclado, escolha Automático, somente inglês ou inglês com um dos três idiomas. A busca usa a mesma opção e mantém o foco ao digitar e navegar entre buscas recentes e resultados.

**Filtrar canais e grupos:** em Canais e grupos, abra o filtro acima da grade e digite parte do nome. A lista é atualizada enquanto você digita, com o mesmo teclado e idioma da Busca. Concluir fecha o editor; limpar o filtro restaura a lista completa.

**Carregamento e foco:** a tela inicial mantém Continuar assistindo disponível e mostra blocos de carregamento enquanto os vídeos dos canais carregam. Se a lista de canais falhar, é possível tentar novamente. Os cartões escurecidos mantêm o contorno de foco.

**Confiabilidade e privacidade:** troca de conta com limpeza isolada e opção de tentar novamente; listas de canais e pesquisa continuam a carregar mesmo com resultados ocultos ou repetidos. Correções de reprodução, controles de fone, reações e Continuar assistindo do launcher. Menos metadados retidos e melhor proteção de backups e diagnósticos.

**Armazenamento:** Bancos de dados recuperáveis, imagens e arquivos temporários agora usam cache com limites automáticos. Limpar o cache mantém seu acesso, histórico e vídeos salvos; há uma opção para tentar de novo quando falta espaço. Sem limite vale só para vídeos.

**Recuperação após limpar o cache:** Os vídeos da página inicial voltam a carregar automaticamente, sem reiniciar o aplicativo.

**Novidades e atualizações:** Abra **Configurações → Sobre → TeleShelf no Telegram** e leia o QR com o celular para abrir [@teleshelf_tv](https://t.me/teleshelf_tv).

**Correções de navegação (0.62.1):** A tela inicial mantém o foco visível após entrar. Ao ocultar um resultado da busca, o foco volta para um resultado próximo ou para o campo de busca. Mudar o idioma mantém a seção Idioma nas Configurações com o foco na opção selecionada. O botão de busca do controle abre a busca do aplicativo em Canais; Voltar retorna ao cartão do canal ou ao editor do filtro. A tela de abertura fica centralizada. A contagem de comentários é atualizada corretamente, inclusive quando chega a zero; se o botão de comentários desaparecer, o foco passa para um controle disponível.

**Leitura de posts (0.62.2):** Os títulos aparecem completos, sem cortar palavras ou emojis nem repetir o título no corpo do texto. Posts que contêm apenas o título deixam de mostrar uma mensagem incorreta de texto ausente.

**Foco nos comentários (0.62.3):** A borda de seleção dos comentários fica totalmente visível, inclusive no primeiro e no último comentário e após rolar a lista.

**[Baixar TeleShelf Pro 0.67.4 · compilação 106](https://github.com/nimec77/teleshelf-pro/releases/latest/download/teleshelf-pro.apk)** · **Código do Downloader: 6320340**

SHA-256 do APK:
```text
b56470e0cf821a90e0756d2904d5b8fd70e365598fd277cf4869bd9fded72810
```
[Disponibilidade das versões](https://github.com/nimec77/teleshelf-pro/releases) ·
[Teste, compra ou restauração](https://t.me/TeleShelfProBot?start=trial)

## Atualizações opcionais do aplicativo

**Erro de verificação no Android 9.** Digite o código **6320340** no Downloader ou use o APK oficial no link acima. Instale a versão **0.66.4 ou posterior** sobre o app existente e selecione **Atualizar**. Seu login, histórico e configurações serão mantidos. Confira a versão em **Configurações → Sobre**.

A partir da versão 0.65.0, o TeleShelf pode oferecer uma atualização quando a tela inicial estiver ociosa ou a tela de acesso estiver estável. Você também pode escolher Verificar atualizações em Configurações → Sobre, em Sobre antes de entrar ou na tela de acesso bloqueado. Lembrar mais tarde adia os lembretes por 72 horas; Pular esta versão oculta essa versão e as anteriores. A verificação manual continua disponível.

Quando solicitado, permita que o TeleShelf instale aplicativos, volte e pressione Atualizar novamente. O download acontece apenas em primeiro plano e usa armazenamento temporário privado. Após a verificação, um novo toque em Instalar abre a confirmação do Android. Instale sobre o aplicativo existente para manter o login, a biblioteca e as configurações. Você pode cancelar ou seguir a instalação manual abaixo. O código do Downloader **6320340** continua apontando para a versão pública mais recente, que pode ser diferente de uma oferta antiga.

As verificações e os downloads de APK acessam o GitHub e sua rede de distribuição. Esses serviços recebem informações comuns de rede, como seu endereço IP. O TeleShelf não envia ID de conta do Telegram, lista de canais, conteúdo, ID de diagnóstico nem análises de atualizações nessas solicitações. Esse tráfego funcional é separado da opção de compartilhar diagnósticos. Consulte a [política de privacidade](../PRIVACY.md).

## Instalação e acesso

Você precisa de Android TV ou Google TV com Android 8.0 ou posterior,
processador ARM de 32 ou 64 bits, internet, controle remoto e Telegram no
celular. Dispositivos Fire TV baseados em Android podem aceitar o APK;
a compatibilidade ainda será verificada. Este APK não oferece suporte a
Vega OS, Apple TV ou x86.

### Baixar diretamente na TV

Baixe o APK oficial pelo link acima ou use o Downloader na TV.
Instale o aplicativo antes de iniciar o teste.

1. Instale **Downloader by AFTVnews** pela loja compatível com sua TV.
   Veja a [página oficial do Downloader](https://www.aftvnews.com/downloader/).
2. Abra o Downloader, digite **6320340** e carregue o endereço.
3. O arquivo **teleshelf-pro.apk** será baixado. Como alternativa, abra
   [Releases](https://github.com/nimec77/teleshelf-pro/releases) → **Assets** →
   **teleshelf-pro.apk**. ZIP/tar.gz de código-fonte não é um instalador.
4. Se solicitado, permita que o Downloader instale aplicativos. A opção pode
   se chamar **Instalar apps desconhecidos** ou **Fontes desconhecidas**;
   o nome e o local variam conforme a TV. Volte ao APK baixado.
5. Selecione **Instalar** e **Abrir**. Para atualizar, instale por cima do
   TeleShelf existente e mantenha os dados para preservar sessão e histórico.

O código **6320340** aponta para o endereço estável do APK no GitHub. Se o
encurtador estiver indisponível, digite o endereço completo no Downloader:

```text
https://github.com/nimec77/teleshelf-pro/releases/latest/download/teleshelf-pro.apk
```

O aplicativo e o processo de instalação foram testados com sucesso em uma TV
física com Android TV.

### Transferir de um celular Android

Se [LocalSend](https://localsend.org/download) estiver disponível na TV e
for utilizável (talvez com um mouse), instale-o no celular e na TV. Conecte ambos
à mesma rede local. No celular, baixe o APK em **Releases → Assets**, envie
o arquivo pelo LocalSend e aceite na TV. Abra o APK no LocalSend ou no gerenciador
de arquivos da TV, permita a instalação por esse app e selecione **Instalar**.
Também é possível salvar o [documento APK oficial no Telegram](https://t.me/teleshelf_pro/42).
O envio do celular à TV usando apenas o controle não foi verificado; pode exigir um mouse.
Usuários de iPhone devem baixar diretamente pelo Downloader na TV.

### Entrar e verificar o acesso

Abra o TeleShelf e escaneie o QR da TV pelo leitor de conexão de dispositivos
do Telegram no celular. Confirme a conexão; digite na TV a senha de verificação
em duas etapas do Telegram se solicitado. Feche o teclado com Voltar e use
**Mostrar senha** ou **Ocultar senha** para conferir a digitação.
Depois, abra @TeleShelfProBot no
celular com a mesma conta e inicie o teste. Se necessário, selecione
**Verificar acesso** na TV. Para acesso existente, envie `/restore` ao bot.

Baixou um ZIP? Escolha o APK em **Assets**. Instalação bloqueada? Verifique
a permissão do app que abre o APK. Para erro de compatibilidade, confira
Android 8.0+, ARM e o certificado oficial. Envie modelo da TV, versão do
Android e erro exato ao [suporte](https://t.me/TeleShelfSupportBot).

Para atualizar, instale o APK oficial por cima do aplicativo existente,
mantendo os dados para preservar o acesso, o histórico e as configurações.
O app pode verificar atualizações; a instalação exige sua confirmação. No primeiro acesso, escaneie o QR da TV com
o Telegram no celular e confirme a conexão do dispositivo.

## Teste de 14 dias e compra

Instale o aplicativo antes de iniciar o teste. No celular, abra
[@TeleShelfProBot](https://t.me/TeleShelfProBot?start=trial) com a mesma conta
do Telegram usada na TV. O prazo começa **somente ao tocar em Start free
trial** no bot. Instalar o APK ou abrir o bot não inicia o prazo. Cada conta
recebe um único teste de 14 dias, inclusive usuários anteriores. Outra TV,
uma reinstalação ou `/restore` mantém a data de término original.

Após o teste, navegar e reproduzir vídeos exige **uma compra única com
Estrelas do Telegram**. Não há assinatura nem modo gratuito permanente.
O bot mostra o preço padrão, **500 Estrelas em todos os países**, antes da confirmação.
Você pode comprar antes do teste. A compra pertence à sua conta do Telegram
e vale até uma revogação assinada, como após um reembolso. Leia `/terms`
no bot Pro antes de comprar; dúvidas de pagamento: `/paysupport` no mesmo bot.

Para restaurar, envie `/restore` ao bot Pro no celular e selecione
**Verificar acesso** na TV, se necessário. A restauração não reinicia o teste.
Suporte, contrato de uso e saída da conta continuam disponíveis com o
conteúdo bloqueado. A TV não envia mensagens ao bot nem gasta Estrelas.

## Arquivos oficiais e ajuda

As versões estão disponíveis no [GitHub Releases](https://github.com/nimec77/teleshelf-pro/releases)
e como documentos APK em [@teleshelf_pro](https://t.me/teleshelf_pro).
Compare o SHA-256 do arquivo com o anúncio da versão. A identificação do
certificado e os comandos estão no [guia principal](../README.md#updates-and-authenticity).

Os vídeos vêm diretamente da sua sessão do Telegram. O bot Pro mantém o id
da conta, as datas originais do teste e registros de compra para acesso e
restauração. Relatórios opcionais ficam desativados até seu consentimento.
[Política de privacidade](https://github.com/nimec77/teleshelf-pro/blob/main/PRIVACY.md)
(versão 1, em vigor desde 18 de outubro de 2026; em inglês). O contrato de uso
está disponível no aplicativo, em Suporte e Sobre.

Suporte do aplicativo: [@TeleShelfSupportBot](https://t.me/TeleShelfSupportBot).
Notícias: [@teleshelf_tv](https://t.me/teleshelf_tv). Idiomas da interface: English, Русский,
Português (Brasil) e Español (Latinoamérica).
