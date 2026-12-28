[README.md](https://github.com/user-attachments/files/36946297/README.md)
# BlocoHost 0.2.14-alpha

Gerenciador local de servidores Minecraft Java Edition para Windows 64 bits (x86-64). Interface em português, em tema escuro, executada no navegador padrão em um endereço **local**. O programa não exige Go, Python ou Java previamente instalados: o Java adequado é baixado na primeira instalação.

## Comece a jogar

1. Extraia o ZIP de distribuição e execute `BlocoHost.exe`. Não é necessário instalar o programa. Ele abrirá o painel no navegador; mantenha a janela de console aberta. Se o navegador não abrir, copie o endereço local exibido no console.
2. Clique em **Novo servidor**, informe um nome, escolha a versão e o tipo. Para um primeiro teste, experimente Vanilla 1.21.1, 4 GB de RAM (se o PC tiver memória suficiente) e porta 25565. Informe os nicks dos jogadores, incluindo o seu, e aceite a EULA se concordar com ela.
3. Clique em **Criar e instalar servidor**. Acompanhe o console até a instalação terminar. Clique em **Iniciar** e aguarde o status Online. O primeiro carregamento pode demorar mais porque o mundo está sendo criado.
4. No Minecraft Java, abra Multijogador > Adicionar servidor. No próprio PC, use `127.0.0.1:25565` (ou a porta que escolheu). Para os amigos, configure a conexão externa abaixo.
5. Ao encerrar a sessão, clique em **Parar e salvar**. Com o servidor parado, você pode clicar em **Fazer backup**. Para encerrar o aplicativo, clique em **Sair do BlocoHost** no menu lateral. Não feche a janela preta à força enquanto houver servidores em execução.

## Amigos pela internet

**Radmin VPN:** instale o programa oficial em todos os PCs (https://www.radmin-vpn.com/br/), crie uma rede privada com senha e peça aos amigos que ingressem nela. O BlocoHost detecta automaticamente adaptadores ativos pelo nome e descrição do driver Windows, inclusive quando o nome da conexão foi alterado. A detecção acontece ao abrir Gerenciar ou Conexão externa e é atualizada a cada cinco segundos. A porta é obtida da configuração real do servidor. Se necessário, marque Usar IP manual e salve os endereços. Autorize a porta TCP do jogo no Firewall do Windows apenas para a rede Radmin; não desative o firewall.

**Playit.gg:** instale o agente oficial em https://playit.gg/, vincule sua conta, crie um túnel do tipo Minecraft Java apontando para 127.0.0.1 e a porta do jogo. Copie o endereço público fornecido (domínio ou IP:porta) para o campo Playit.gg no BlocoHost e salve. O BlocoHost não cria, autentica ou inicia o túnel; mantenha o agente oficial ativo. Os amigos não precisam instalar Playit nem VPN. O plano gratuito suporta o tipo Minecraft Java conforme as condições do provedor.

Ambos podem coexistir; os endereços são independentes e podem ser salvos com o servidor online. A whitelist/blacklist continuam independentes do método de conexão. O painel administrativo permanece restrito ao loopback e nunca deve ser encaminhado pelo túnel. Mantenha o computador e o servidor ligados durante o jogo. A detecção de IP não confirma conectividade entre os participantes.

## Guia de comandos (introduzido em 0.2.1)

- Abra **Gerenciar > Console > Comandos** para exibir ou recolher a biblioteca. Pesquise por nome, descrição ou categoria; passe o mouse sobre o ícone **?** (ou use Tab para focá-lo) para ver a descrição em português e uma sintaxe de referência.
- Com o servidor online, clique em um comando para preencher o campo do console, complete os argumentos e clique em Enviar. A seleção não executa nada automaticamente. O botão Ajuda solicita `help <comando>` diretamente ao servidor.
- **Consultar servidor (help)** solicita `help` e tenta identificar as entradas na resposta durante dez segundos. Use **Somente detectados** para filtrar os resultados encontrados na instância em execução. O console sempre mostra a resposta original; versões antigas, saídas paginadas ou loaders com formatos diferentes podem exigir consulta manual (`help`, `help 2` quando aplicável). A lista estática é uma referência de várias versões e não significa que todos os comandos sejam compatíveis. Alguns exigem contexto de jogador ou permissões específicas; o console local é privilegiado. Comandos de mods sem descrição conhecida mostram a sintaxe recebida e permitem solicitar ajuda ao próprio servidor.
- Referência: https://minecraft.wiki/w/Commands e https://minecraft.wiki/w/Commands/help.

## Controle de acesso e identidade

- Em Gerenciar > Controle de acesso (com o servidor online, as alterações são salvas para a próxima inicialização): alterne entre privado (whitelist) e público (qualquer conta autenticada que alcance a porta). A blacklist continua aplicada; operadores podem ter exceções à whitelist pelas regras nativas do jogo. A autenticação oficial permanece ligada. O jogo escuta nas interfaces de rede, incluindo Radmin e LAN; limite a porta pelo firewall conforme desejado.
- Configure nicks da whitelist, blacklist e operadores por nível. O BlocoHost resolve UUIDs oficiais para novos nomes e salva `whitelist.json`, `banned-players.json` e `ops.json`. Mudanças passam a valer na próxima inicialização. Os banimentos por IP já existentes não são alterados. Faça backup antes de editar listas existentes.
- Netherite (OP 4): comandos de controle do servidor; Diamante (OP 3): moderação e gestão de operadores; Ouro (OP 2): comandos do jogo, inclusive /give e /gamemode; Ferro (OP 1): proteção de spawn e permissões básicas; Cobre (nível 0): cargo de confiança do BlocoHost, sem status de operador, sem acesso ao painel e sem exceção à whitelist. Cadastre também na whitelist para entrada em servidor privado. Cobre é registrado em `blocohost-copper.json`, nunca em `ops.json`; um OP atribuído diretamente no jogo prevalece na leitura. A lista de permissões nativas não permite definir comandos individuais. Novos /op usam nível padrão 2. Mods e versões podem alterar essas regras. A edição gráfica é destinada a versões 1.7.6 ou posteriores. A atualização mantém os níveis numéricos já gravados: Supremo passa a Netherite, Ouro antigo passa a Diamante, Diamante antigo passa a Ouro e Bronze passa a Ferro, sem elevar privilégios.
- Envie PNG/JPG para o ícone do servidor. O BlocoHost recorta para 64×64 e salva `server-icon.png`. Versões antigas podem não exibir ícones no Minecraft.
- O seletor de versão mostra o catálogo completo oficial (releases, snapshots, betas e alphas disponíveis), com filtros e busca. Nem toda versão possui servidor oficial ou loader/Java compatível.

## Modpacks

### Minha biblioteca

- Em **Minha biblioteca**, envie ZIP/MRPACK (até 8 GiB por arquivo), defina nome, versão, loader, build e capa PNG/JPG. A biblioteca mantém cópias locais em `%APPDATA%\BlocoHost\modpacks`, independentes do arquivo original e de cada servidor. Use **Criar servidor** para reutilizar o pacote; confirme a versão e build, sobretudo em ZIPs.
- A seleção de pacotes online continua disponível em Modpacks. Downloads online escolhidos diretamente não são arquivados automaticamente na biblioteca; os uploads locais são preservados.

### CurseForge

- Acesse **Modpacks > CurseForge** e informe sua chave aprovada (https://console.curseforge.com/). A chave não é salva em disco nem enviada aos servidores de download.
- Selecione a versão desejada; o BlocoHost prioriza o Server Pack vinculado, quando disponível. Sem Server Pack, tenta importar o manifesto da versão selecionada.
- A chave é usada exclusivamente na seleção do catálogo online CurseForge. Arquivos locais ou da biblioteca não utilizam a API CurseForge. O manifesto local ainda informa a versão exata e o loader, quando presente.
- Para importação local, use um ZIP de servidor pronto ou um ZIP com as pastas `mods`, `config`, `defaultconfigs`, `kubejs`, `datapacks` e outras pastas necessárias da instância já instalada oficialmente. Não inclua arquivos pessoais, saves desnecessários ou credenciais. Se não houver manifesto, escolha manualmente o Minecraft, o loader e o build exatos. Se houver manifesto e mods já presentes, a importação usa somente os arquivos locais, sem verificar que todos os mods referenciados estão presentes.
- O download automático respeita a disponibilidade de URLs pela API; não contorna as restrições de distribuição. Na importação local de ZIP, os mods são preservados; o loader decide a compatibilidade. Em pacotes obtidos pelo catálogo online ou pelo formato MRPACK, mods Fabric/Quilt que declaram explicitamente ambiente `client` podem ser removidos da cópia do servidor. Mods sem metadados de ambiente podem exigir intervenção manual. Alguns packs requerem scripts próprios, arquivos ou datapacks em caminhos especiais; não há garantia de compatibilidade universal.

### Modrinth

- Pesquise em **Modpacks > Modrinth** sem chave ou importe um `.mrpack` local.
- O manifesto indica a versão do Minecraft e o loader. São baixados os arquivos de servidor com verificação de SHA-512; arquivos exclusivamente de cliente ou opcionais do servidor não são instalados. Conteúdo de `overrides` e `server-overrides` nas pastas reconhecidas é copiado. Alguns packs precisam de ajustes adicionais.

### Mods individuais / mundo existente

Pare o servidor, faça um backup e abra **Arquivos**. Coloque seus mods compatíveis na pasta `mods`. Para importar um mundo existente, copie a pasta do mundo para a pasta do servidor (normalmente `world`, confirme `level-name` em `server.properties`). Não troque uma versão de Minecraft ou modpack de um mundo existente sem fazer backup e verificar a compatibilidade.

## Dados e segurança

- `%APPDATA%\BlocoHost\servidores\<id>`: instâncias, mundos, configurações, logs.
- `%APPDATA%\BlocoHost\java`: JDKs Eclipse Temurin baixados e compartilhados entre servidores.
- `%APPDATA%\BlocoHost\backups\<id>`: backups ZIP manuais, com o servidor parado. Para restaurar, faça uma cópia dos dados atuais e, com o aplicativo fechado, extraia o ZIP na pasta da instância correspondente. Não extraia pacotes de origem desconhecida.
- `BLOCOHOST_DATA` pode apontar para outra pasta, antes de abrir o aplicativo (avançado).
- Se o programa for fechado abruptamente, a versão 0.2.2 tenta recuperar o marcador `.host.lock` somente se o PID anterior não existir e não houver processo Java ativo. Se houver algum Java, encerre os servidores de forma segura e feche o Minecraft antes de tentar novamente. Não apague a pasta de dados.
- Mods e modpacks contêm código executável. Use apenas fontes de confiança, não execute o aplicativo como administrador e mantenha backups externos. Os downloads são feitos por HTTPS; são verificados os checksums de Java, Vanilla e arquivos Modrinth, e os checksums SHA-1 CurseForge quando fornecidos. Os instaladores dos loaders são obtidos em seus repositórios oficiais. O painel escuta apenas em `127.0.0.1`, exige token de sessão nas APIs e verifica Host/Origin.
- O executável inicial não é assinado digitalmente. O Windows pode mostrar um aviso de reputação. Você pode conferir o hash SHA-256 fornecido e compilar a partir do código-fonte se preferir. Não desative o antivírus ou as proteções do Windows.

## Estado do projeto

**Alpha, não é uma versão de produção.** Implementação inicial de Vanilla, Fabric, Forge, NeoForge e Quilt usando catálogos e instaladores públicos. A disponibilidade de versões é dinâmica; versões históricas, snapshots e builds incomuns podem não possuir servidores ou Java compatíveis. Não inclui Bedrock, Paper/Spigot/Purpur, VPN embutida, painel remoto, atualização automática, backups agendados ou restauração gráfica. O limite de RAM exibido é o configurado, não a memória real do processo. 

Validação realizada: compilação cruzada para Windows x64; testes automatizados de caminhos/ZIP, configurações, manifesto Modrinth, proteção da API, ciclo de vida com Java simulado, backup e carregamento de metadados; testes automatizados da biblioteca, upload de ícones e níveis de acesso, além da verificação de sintaxe JavaScript. Na versão 0.2.3, o fluxo visual de seleção de tipo e cargos foi validado no Chromium com respostas simuladas (sem downloads reais). A navegação direta para o painel local não foi validada no navegador deste ambiente. Não foram executados o `.exe` no Windows nem os downloads reais dos loaders e modpacks neste ambiente; a validação completa deve ocorrer em um PC Windows, começando por Vanilla. As integrações dependem de APIs de terceiros e podem mudar. A publicação em GitHub e a escolha de licença ainda não foram realizadas.

## Código-fonte / compilação

O projeto usa apenas a biblioteca padrão do Go e HTML/CSS/JavaScript incorporados no executável via `embed`. Não há dependências npm. Para desenvolver, instale Go 1.23 ou mais recente.

```powershell
go test ./...
go build -trimpath -ldflags="-s -w" -o BlocoHost.exe .
.\BlocoHost.exe
```

Para gerar o executável em Linux:

```bash
CGO_ENABLED=0 GOOS=windows GOARCH=amd64 go build -trimpath -ldflags='-s -w' -o BlocoHost.exe .
```

## GitHub

1. Crie um repositório no GitHub (privado enquanto valida a versão).
2. Envie o conteúdo desta pasta (incluindo `.github/workflows/build.yml` e `.gitignore`), não o ZIP como único arquivo.
3. Em Actions, o workflow executa os testes e cria um artefato Windows x64 a cada push ou manualmente. Para disponibilizar ao público, faça uma Release e anexe o ZIP/EXE e hash depois da validação no Windows.
4. Escolha explicitamente uma licença antes de publicar como código aberto. Não envie API keys, mundos, arquivos de Java, modpacks ou dados pessoais ao repositório.

## Serviços utilizados

- Minecraft EULA: https://www.minecraft.net/en-us/eula
- Catálogo Mojang: https://piston-meta.mojang.com/mc/game/version_manifest_v2.json
- Eclipse Adoptium: https://api.adoptium.net/
- Fabric: https://meta.fabricmc.net/
- Forge: https://files.minecraftforge.net/
- NeoForge: https://docs.neoforged.net/
- Quilt: https://quiltmc.org/en/install/server/
- CurseForge API: https://docs.curseforge.com/rest-api/
- Modrinth: https://docs.modrinth.com/
- Radmin VPN: https://www.radmin-vpn.com/

© 2026 Alex_az10. BlocoHost é um projeto independente; não é um produto oficial nem afiliado à Mojang, Microsoft, CurseForge, Modrinth Radmin ou Playit.gg.

## Correção de inicialização (0.2.2)

- Extraia o ZIP e execute `Iniciar-BlocoHost.bat` para manter visíveis os erros de inicialização. O executável também funciona diretamente.
- O log de inicialização fica em `%APPDATA%\BlocoHost\inicializacao.log` (ou na pasta indicada por `BLOCOHOST_DATA`).
- Se o navegador não abrir, copie o endereço `Painel` da janela de console; ele também fica em `painel.txt` enquanto o host estiver ativo.
- O marcador legado é recuperado apenas quando a lista de processos confirma que não há PID antigo nem Java ativo. O novo bloqueio de instância é liberado pelo sistema operacional mesmo após encerramento abrupto. Nenhum mundo é removido.

## Melhorias de interface (0.2.3)

- A escolha de Vanilla, Fabric, Forge, NeoForge ou Quilt fica em uma faixa compacta acima do catálogo de versões; em telas estreitas, a faixa permite rolagem horizontal. O filtro de categoria e a busca de versões ficam lado a lado em telas amplas.
- Cinco cargos de minério com ícones pixel art originais, seletor na ordem hierárquica e Cobre como padrão para novos cadastros, sem privilégios de operador. A atribuição de níveis permanece restrita ao servidor parado.
- Mantidas as correções de inicialização de 0.2.2.

## Melhorias (0.2.4)

- Conexão & recursos: cartão compacto, sem esticar na altura do console, com campos e botões alinhados.
- O botão Mostrar comandos permanece fora do painel recolhível, permitindo reabri-lo a qualquer momento.
- Em Conexão & recursos > Chat do jogo, marque **Ocultar retorno dos comandos no chat** para enviar automaticamente `gamerule sendCommandFeedback false` e `gamerule commandBlockOutput false` (nomes modernos a partir da 1.21.11/25w44a). Desmarcar envia `true`. A preferência é individual e persistida, aplicada na hora se online ou quando o servidor estiver pronto. Não modifica `logAdminCommands`. Antes da primeira alteração, as regras existentes não são sobrescritas. O console exibe as respostas do Minecraft; mensagens explícitas, como `/say`, ou de mods podem continuar aparecendo. Compatibilidade prevista para releases Java 1.8+; versões experimentais não reconhecidas podem exigir configuração manual.

## Melhorias (0.2.5)

- Retorno do Playit.gg ao painel de conexão, com endereço público separado por servidor e instruções para o agente oficial. Não requer assinatura paga para o túnel Minecraft Java, sujeito aos limites do provedor.
- Detecção Radmin automática por nome e descrição da interface, com atualização periódica e opção manual; não assume que todo endereço 26.x.x.x seja Radmin.
- A porta do jogo é usada automaticamente nos endereços local e Radmin; endereços Playit mantêm a porta externa informada pelo provedor. A edição de endereços funciona com o jogo ligado e não altera a RAM, porta, whitelist, blacklist ou autenticação.
- Validação: testes Go (incluindo corrida), análise estática Linux/Windows, testes JS, compilação Windows x64 e teste de interface Chromium com respostas simuladas. A leitura do adaptador real e a conexão de jogadores precisam de teste em Windows.

## Melhorias (0.2.6)

- Controle de acesso pode ser editado e salvo com o servidor online. Os níveis individuais nativos são aplicados com o jogo parado, antes da próxima inicialização; até lá, as permissões atuais permanecem ativas. O painel sinaliza alterações pendentes e preserva as cinco categorias. Alterações posteriores efetuadas por comandos no jogo podem ser substituídas pela configuração pendente. Se a aplicação falhar, a inicialização é bloqueada para revisão; salve novamente com o servidor parado.
- Botão × limpa a seleção de imagem sem apagar o ícone já salvo. A troca de ícone continua exigindo servidor parado.

## Melhorias (0.2.7)

- Recursos do servidor: RAM e porta podem ser editadas e salvas com o servidor online. O BlocoHost não reinicia o jogo automaticamente. Os valores pendentes são persistidos e aplicados antes da próxima inicialização; enquanto isso, os endereços local e Radmin continuam exibindo a porta em uso. Com o servidor parado, os valores são salvos imediatamente na configuração da instância e a porta é escrita no arquivo `server.properties` na próxima inicialização.
- Se mudar a porta, ajuste o destino local do túnel Playit.gg e as regras de firewall necessárias. Uma porta em uso por outra instância ativa impede a inicialização.

## Revisão geral (0.2.8)

- Restaurado o campo de importação direta de ZIP/MRPACK, que estava oculto. Ao trocar de origem, o pacote anterior é desmarcado; a API rejeita origens conflitantes.
- Catálogo de versões com botão para tentar novamente, inclusive após falha de conexão, e sincronização com o seletor ao voltar à criação.
- Evita cliques duplicados em ações do servidor, atualiza o painel após solicitações concorrentes e recupera o estado de conexão quando o serviço responde novamente.
- Verifica se a porta está disponível antes de iniciar. O botão de parada também aceita uma solicitação durante a preparação do Java; o encerramento aguarda o término da etapa em andamento.
- Alterações de conexão feitas durante a instalação são preservadas. O ícone pode ser trocado com o servidor em execução; reinicie para atualizar sua apresentação no Minecraft.
- Permissões, recursos, biblioteca, console e rede foram reavaliados. RAM/porta e alterações de acesso salvas enquanto o jogo está rodando só entram em vigor na próxima inicialização.
- Teste de interface reproduzível: `python tests/ui_audit.py` (requer Playwright e Chromium; variável `CHROMIUM` permite escolher o executável). As respostas externas são simuladas. Testes Go usam diretórios temporários e, para o ciclo de vida, um processo Java simulado. Nenhuma conexão real com jogadores foi realizada.

Validação desta distribuição: testes Go com detector de corridas, análise `go vet`, testes JavaScript, fluxo de interface Chromium com APIs simuladas, inicialização/encerramento reais do painel HTTP no Linux, compilação cruzada Windows x64. Permanecem pendentes os testes nativos no Windows, downloads reais dos loaders/Java, chave CurseForge e conectividade real via Radmin/Playit. Não há garantia de que todos os modpacks sejam compatíveis.

## 0.2.9 — Correção de importação de modpacks e diagnóstico

- Manifestos CurseForge passam a ser interpretados em vez de rejeitados simplesmente por não conterem `mods/`. O loader do manifesto prevalece sobre a seleção manual.
- Importação pela biblioteca lê os metadados de manifestos CurseForge. O catálogo pode selecionar exportações de cliente sem Server Pack.
- O botão **Detalhes do erro**, ao lado do status, apresenta a mensagem registrada, versão, loader, Java, RAM, orientação geral, últimos 200 registros do console e acesso à pasta do servidor.
- Se uma instalação antiga falhou, crie uma nova instância com o pacote original; não apague a anterior se tiver arquivos ou mundos que deseja preservar.
- Testes desta versão: Go com detector de corrida, go vet, JS, Chromium com APIs simuladas (incluindo abertura do diagnóstico e consulta aos logs). Downloads CurseForge e hashes foram testados com respostas simuladas, sem chave real ou partida de Cobbleverse no Windows.

## 0.2.10 — Importação local independente da chave CurseForge

- O formulário Novo servidor não solicita chave. A chave da sessão do catálogo não é enviada para importações locais ou da biblioteca; o backend também ignora chaves recebidas nesses fluxos.
- Corrigida a identificação de ZIPs contendo apenas a pasta mods/, pastas externas, overrides/mods/, server-overrides/mods/ e overrides personalizados declarados no manifesto.
- Manifestos sem JARs são informados como pacotes incompletos, antes do download de Java e do loader. Exporte os arquivos já instalados ou utilize o Server Pack oficial. Um manifesto não contém os arquivos referenciados.
- Arquivos locais não são resolvidos por API, mesmo com chave configurada. A instalação do Java e loader continua podendo exigir internet. A presença de alguns JARs não confirma a integridade de todas as dependências.

## 0.2.11 — Diagnóstico de dependências Fabric

- Verificação preliminar dos IDs de mods e dependências obrigatórias em JARs locais, incluindo aliases e JARs internos declarados. É indicativa: não resolve restrições de versão nem substitui o Fabric Loader.
- Após uma falha de inicialização Fabric, o diagnóstico destaca os IDs de dependências ausentes reportados pelo próprio loader, mantendo os registros detalhados.
- Não baixa dependências aleatórias nem exige API CurseForge na importação local. Para reparar uma instância, abra Arquivos e complete mods/ com os arquivos da versão exata, ou crie outra instância com o pacote completo.

## 0.2.12 — Importação completa de pastas e Forge oficial

- Catálogo de builds Forge no repositório oficial vinculado ao site https://files.minecraftforge.net/net/minecraftforge/forge/. O build indicado pelo manifesto prevalece; sem manifesto, escolha o build exato ou deixe vazio para o recomendado/latest oficial. A versão Fabric nunca é convertida para Forge. O instalador oficial é executado em modo servidor (`--installServer`) e o programa utiliza os argumentos/JAR da coordenada instalada, sem selecionar arquivos de outros builds.
- ZIP local: procura pastas de conteúdo em wrappers, preserva pastas específicas dos mods e combina overrides, confere SHA-256 dos JARs copiados e informa a quantidade em `mods/`. Conflitos de arquivos JAR com mesmo nome e conteúdo diferente são reportados. Não usa a API CurseForge nem baixa dependências ausentes. Não remove mods do ZIP local por heurística; mods de cliente incompatíveis podem exigir um Server Pack. O Fabric continua responsável pela verificação final.
- Não copia bibliotecas/runtime/scripts de inicialização externos nem executa os scripts do ZIP. Isso evita substituir o loader oficial. Pastas de logs, backups e saves de cliente também não são importadas. Modpacks que dependem de scripts especiais ou não incluem dependências não são garantidos.
- Crie nova instância para validar a importação; atualizar o aplicativo não reinstala automaticamente instâncias antigas. Faça backup antes de qualquer alteração no mundo.


## 0.2.13 — Importar pasta do modpack instalado

- Em Novo servidor, escolha **Escolher pasta instalada** e selecione a pasta da instância com `mods/`, por exemplo a pasta aberta pelo menu do CurseForge. Não use Exportar perfil, que pode conter apenas referências.
- A versão e o loader são lidos de `minecraftinstance.json` ou `manifest.json`, quando disponíveis. Sem esses metadados, configure a versão e o loader corretos manualmente.
- O inventário da origem e a verificação SHA-256 dos JARs são realizados antes de instalar o motor. Dependências Fabric ausentes detectadas interrompem a instalação com diagnóstico; o teste é preliminar e não garante compatibilidade completa.
- A importação local não consulta a API CurseForge nem altera a pasta original. Não baixa JARs ausentes a partir de IDs sem autorização. Use a instância instalada ou o Server Pack oficial; modpacks que exigem scripts ou mods de cliente incompatíveis podem precisar de ajustes.
- Os servidores existentes continuam na pasta de dados. Crie uma nova instância com o conteúdo completo.


## 0.2.14 — Importador ZIP integral e arrastar/soltar

- Arraste um ZIP/MRPACK na área da tela Novo servidor ou clique em Selecionar ZIP do computador. O pacote é guardado na biblioteca e selecionado automaticamente.
- Prévia de metadados em subpastas; a instalação examina todo o ZIP, inclusive quando o manifesto e a pasta mods estão em diretórios diferentes. Quando o pacote não declara a versão/build exatos, informe os valores corretos.
- Inventário recursivo dos JARs, incluindo pastas mods aninhadas, JARs soltos com metadados Fabric/Quilt/Forge/NeoForge e ZIPs internos reconhecidos como pacotes. Cada JAR distinto é copiado para mods e conferido por SHA-256. JARs internos de um mod não são separados. Não são usados scripts ou bibliotecas do motor do ZIP; o loader continua vindo de seus repositórios oficiais.
- Configurações e pastas de conteúdo reconhecidas são preservadas; conflitos de JARs de mesmo nome com conteúdo diferente são reportados. Conteúdo de client-overrides é excluído de servidor. Limites de segurança: 20 GiB descompactados, 16 ZIPs internos e até 3 níveis de ZIP interno.
- ZIP local usa somente os arquivos presentes, sem API CurseForge. MRPACK com referências pode precisar baixar arquivos via Modrinth. Manifestos não contêm os JARs; o log distingue JARs físicos e mods selecionados. Não é possível recuperar arquivos ausentes do ZIP apenas lendo o manifesto.
- Validação: testes Go (inclusive 24 JARs em estrutura com manifesto separado, subpastas e ZIP interno), race detector, vet, testes JS, interface Chromium com API simulada e compilação cruzada Windows x64. Não foi testado o ZIP real do usuário nem a partida real no Windows.
