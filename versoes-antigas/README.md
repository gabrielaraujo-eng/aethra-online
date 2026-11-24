# Versões antigas do Aethra Online

Esta pasta preserva snapshots completos do jogo para consulta e recuperação. Cada diretório contém os arquivos da versão correspondente. As versões **1.0 a 2.6.2** foram importadas do Google Drive e não possuem um changelog técnico por commit; nesses casos, a descrição resume a evolução visível do snapshot, sem inventar alterações pontuais.

## Histórico de versões

### RPG 1.0
Primeiro protótipo do RPG, com a base inicial do jogo, interface simples, personagem e estrutura original em `game.js`, `index.html` e `style.css`.

### RPG 2.0
Expansão da base do protótipo, com mais código de jogo, interface e sistemas de RPG preservados no snapshot.

### RPG 2.1
Grande evolução estrutural, com expansão do mundo, da interface e dos sistemas de gameplay. É o primeiro snapshot significativamente maior da série antiga.

### RPG 2.2
Continuação da expansão de conteúdo e dos sistemas de jogo, com interface e código mais completos.

### RPG 2.3
Nova evolução do mundo e dos sistemas de exploração, com aumento do conteúdo e da complexidade do jogo.

### RPG 2.4
Consolidação e reorganização do conteúdo existente, mantendo a base expandida das versões 2.x.

### RPG 2.5
Edição ampliada do RPG antigo, com mais conteúdo, sistemas e refinamentos visuais na interface.

### RPG 2.6
Última grande etapa da linha antiga antes das versões 2.6.x incrementais. Reúne a base de gameplay, interface e conteúdo que deu origem ao Aethra Online.

### RPG 2.6.1
Atualização incremental da versão 2.6, com ajustes de conteúdo e código preservados no snapshot do Drive.

### RPG 2.6.2
Último snapshot do RPG antigo importado do Drive antes da linha Aethra Online 2.6.3. Mantém a evolução incremental da base 2.6.

### Aethra Online 2.6.3
Primeiro snapshot do Aethra Online separado como projeto próprio. Mantém campanha, criação de personagem, equipamentos, habilidades, missões, conquistas, minijogos, Arena Infinita, Desafio dos Chefes, configurações e salvamento local.

### Aethra Online 2.6.4 a 2.6.10
Linha de atualizações incrementais do Aethra Online, preservando e refinando os sistemas principais. Os snapshots foram importados do histórico publicado, mas não trazem um changelog individual confiável para cada número; por isso, não são atribuídas mudanças específicas sem evidência no arquivo da versão.

### Aethra Online 2.6.11
Organização do jogo como projeto independente, com documentação própria, metadados, controles, compatibilidade e arquitetura mais bem descritos. Também preserva validações de save, área de conquistas e integração controlada com o Arcade.

### Aethra Online 2.6.12
Adiciona e documenta a criação de personagem com barba, incluindo barba curta, cheia e cavanhaque.

### Aethra Online 2.6.13
Adiciona a configuração persistente da animação da roleta de refino, permitindo mostrar a roleta ou resolver o aprimoramento rapidamente.

### Aethra Online 2.6.14
Reforça a segurança da integração com o Arcade, validando origem, remetente, tipo e payload das mensagens recebidas.

### Aethra Online 2.6.15
Versão incremental de estabilização e documentação, mantendo os sistemas de salvamento, conquistas, refino e integração do Aethra Online.

### Aethra Online 2.6.16
Melhora a acessibilidade da área de conquistas, com foco por teclado e semântica mais adequada.

### Aethra Online 2.6.17
Versão incremental de estabilização dos sistemas do projeto independente, mantendo as melhorias de acessibilidade, salvamento e integração do Arcade.

### Aethra Online 2.6.18
Versão incremental de estabilização do jogo e da documentação, sem uma mudança individual registrada no snapshot arquivado.

### Aethra Online 2.6.19
Adiciona cavernas exploráveis com baús de recompensa persistidos por personagem.

### Aethra Online 2.6.20
Melhora a acessibilidade dos ícones de conquistas, incluindo estados e foco, mantendo as cavernas e os baús persistentes.

### Aethra Online 2.6.22
Versão preservada antes da correção principal do salvamento manual pelas Configurações. Também mantém as melhorias acumuladas de acessibilidade, roleta de refino, cavernas, baús e integração com o Arcade.

## Versões posteriores

As versões **2.6.23 a 2.6.27** foram publicadas na raiz do repositório, mas não tinham sido arquivadas nesta pasta. Os snapshots seguintes, **2.6.28 a 2.6.31**, estão incluídos abaixo.

### Aethra Online 2.6.28
Snapshot completo da versão que:

- restaura a dificuldade **Gabriel** na criação;
- ativa o bônus secreto somente quando nome, classe, aparência e dificuldade correspondem às especificações do código GABRIEL;
- remove as cavernas que pareciam buracos no mapa;
- restaura a água/oásis ao comportamento anterior;
- substitui as cavernas por oito baús fixos espalhados pelo mapa;
- exibe os baús também como marcadores no mapa;
- preserva as correções de salvamento, roleta de refino e demais melhorias anteriores.

### Aethra Online 2.6.29
Snapshot completo da versão publicada após a correção do validador `lastSaveAt`, que impedia salvar personagens normalmente. Mantém as funcionalidades da 2.6.28, incluindo a dificuldade Gabriel e o bônus secreto associado à criação do personagem.

### Aethra Online 2.6.30
Snapshot da versão que adiciona a escolha independente da cor da barba e migra os saves antigos sem alterar a aparência existente. Também preserva o código Gabriel e a compatibilidade de salvamento.

### Aethra Online 2.6.31
Snapshot completo da versão que eleva o nível máximo para 1000 e disponibiliza ao personagem Gabriel os pontos de atributo e habilidade correspondentes à progressão.

## Observação

A versão atual do jogo continua na raiz do repositório. Quando uma nova versão for publicada, ela deve ser copiada para `versoes-antigas/aethra-VERSÃO` e incluída neste histórico com suas mudanças confirmadas.
