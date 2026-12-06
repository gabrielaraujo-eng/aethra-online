# Aethra Online

> RPG 2.5D de exploração, evolução e aventura criado por [Gabriel Lúcio de Araújo](https://github.com/gabrielaraujo-eng).
![Top Language](https://img.shields.io/github/languages/top/gabrielaraujo-eng/aethra-online)
![Languages Count](https://img.shields.io/github/languages/count/gabrielaraujo-eng/aethra-online)
![Code Size](https://img.shields.io/github/languages/code-size/gabrielaraujo-eng/aethra-online)
![Repository Size](https://img.shields.io/github/repo-size/gabrielaraujo-eng/aethra-online)

<p align="center">
  <a href="https://gabriel-lucio-arcade-c27ec.web.app/arcade/jogos/rpg/">
    <img src="./assets/aethra-cover.png" alt="Capa do Aethra Online com um herói diante da Vila de Aethra, do Cristal da Aurora e da fenda do Abismo" width="100%" />
  </a>
</p>

<p align="center"><strong><a href="https://gabrielaraujo-eng.github.io/aethra-online/">▶ Jogar Aethra Online</a></strong></p>

**Aethra Online** é uma aventura de navegador ambientada em um reino ameaçado pelo Abismo. Crie seu herói, explore a Vila de Aethra e suas regiões, converse com personagens, cumpra missões, evolua habilidades, equipe itens e enfrente os guardiões do Cristal da Aurora.

## Jogar

- **[Ver o código no GitHub](https://github.com/gabrielaraujo-eng/aethra-online)**
- **[Abrir no Arcade Gabriel](https://gabriel-lucio-arcade-c27ec.web.app/arcade/jogos/rpg/)**
- **[Ver o catálogo de jogos do Arcade](https://gabriel-lucio-arcade-c27ec.web.app/jogos/?id=rpg)**

## Versão atual

A versão atual integrada ao Arcade é a **RPG 2.6.32** e aparece no catálogo como **Aethra Online**.

## Favorita do criador

A versão **RPG 2.6.3** é a favorita do criador. Ela representa uma fase marcante do desenvolvimento e continua preservada na pasta [`versoes-antigas`](./versoes-antigas/), junto com o histórico das versões arquivadas.

## O que foi melhorado nesta separação

Esta versão foi organizada como um projeto independente a partir da versão publicada do RPG, sem misturar os arquivos de planejamento do Arcade. Além da documentação própria, foram ajustados:

- título, descrição, autoria e URL canônica para o novo repositório;
- metadado de tema para melhor integração com navegadores e dispositivos móveis;
- documentação de controles, salvamento, compatibilidade e arquitetura;
- workflow pronto para publicação no GitHub Pages;
- links claros entre o RPG, o Arcade Gabriel e o portfólio do autor.

O jogo continua preservando as funcionalidades existentes: criação de personagem com pele, cabelo, penteado e barba (curta, cheia ou cavanhaque), agora com a cor da barba escolhida independentemente da cor do cabelo; progressão até o nível máximo 1000 com pontos de atributo e habilidade distribuíveis; venda em massa de itens comuns e raros inferiores ao equipamento; configuração persistente para mostrar ou resolver rapidamente a roleta de refino, campanha principal, Arena Infinita, Desafio dos Chefes, inventário, equipamentos, habilidades, missões, conquistas, minijogos, configurações, salvamento local e exportação/importação de personagem.

## Controles

| Ação | Teclado e mouse | Touch |
| --- | --- | --- |
| Movimento | `WASD` ou clique no chão | joystick virtual |
| Câmera | arrastar com o botão direito | arrastar na tela |
| Interagir | `E` | botão/ação na interface |
| Ataque e habilidades | teclas exibidas na barra inferior | botões na tela |
| Menus | `Esc` e botões do HUD | botões do HUD |
| Conversa | `Enter` | toque nas opções |

O jogo adapta a qualidade gráfica e os controles quando detecta uma tela touch. Para áudio, é necessário permitir a interação inicial do navegador.

## Rodar localmente

O projeto não precisa de build nem de dependências instaladas. Sirva a pasta por HTTP para que os módulos e os recursos do navegador funcionem normalmente:

```bash
python3 -m http.server 8000
```

Depois abra <http://localhost:8000>.

Também é possível usar qualquer servidor estático, como o Live Server do VS Code. Abrir o arquivo diretamente com `file://` pode limitar alguns recursos do navegador.

## Stack

- HTML, CSS e JavaScript no mesmo arquivo para facilitar a distribuição;
- [Three.js r128](https://threejs.org/) para o mundo 3D, câmera, iluminação e pós-processamento;
- Google Fonts — Cinzel e Nunito;
- `localStorage` versionado como armazenamento primário para configurações e slots de personagem;
- saves validados por schema versionado, com limites para progresso, itens, quests, coordenadas e habilidades, incluindo slots de equipamento válidos e IDs de itens únicos;
- último save válido mantido como backup por slot para recuperação automática de corrupção;
- bibliotecas Three.js r128 com SRI, carregamento sequencial, timeout e fallback local versionado quando uma CDN falhar;
- HUD, combate e controles com landmarks semânticos, nomes acessíveis, regiões ao vivo separadas para log, combate e quests, barras ARIA, foco visível e movimento reduzido;
- hotfix do carregador de bibliotecas: fallback CDN/local recria o elemento de script para evitar travamento na tela de carregamento;
- área de conquistas reorganizada em categorias e filtros, com contagem baseada apenas nas conquistas oficiais;
- cavernas exploráveis com baús de recompensa persistidos por personagem;
- ícones de conquistas renderizados como SVGs próprios, sem dependência de emojis do sistema, com estados e foco acessíveis;
- área de identificação no menu com versão, personagem, progresso, tempo total, tempo da sessão e último salvamento;
- venda em massa da bolsa com confirmação detalhada dos itens vendidos e preservados;
- `postMessage` para enviar o nível do jogador ao Arcade quando incorporado em um `iframe`.

O jogo é uma experiência client-side. Não há backend próprio neste repositório e nenhum dado pessoal é enviado pelo jogo de forma independente.

## Estrutura

```text
.
├── index.html                 # jogo completo e autocontido
├── README.md                  # documentação do projeto
└── .github/workflows/pages.yml # publicação no GitHub Pages
```

## Privacidade e dados locais

Os personagens, configurações e progresso ficam no `localStorage` versionado do navegador. A integração com o Arcade é opcional e serve apenas para sincronização; se o navegador bloquear o armazenamento, o jogo avisa em qualquer leitura ou gravação para que você exporte o personagem. Use **Exportar personagem** dentro do jogo para gerar um código de backup e **Importar personagem** para restaurá-lo em outro navegador. Limpar os dados do site pode apagar os slots locais.

Quando o RPG é aberto pelo Arcade, o jogo envia apenas o resultado de pontuação previsto pela integração (`arcade:result`) e o snapshot de salvamento (`arcade:save`) para a janela pai. O jogo só envia mensagens quando está incorporado pelo Arcade autorizado, usando uma origem explícita e validação de origem, remetente, tipo e payload nas mensagens recebidas.

## Roadmap

- separar CSS e JavaScript em módulos menores sem alterar a experiência atual;
- adicionar testes de fumaça para a abertura, criação de personagem e salvamento;
- revisar o carregamento das dependências CDN e oferecer uma estratégia offline;
- melhorar acessibilidade de menus, diálogos e indicadores do HUD;
- adicionar uma página de changelog para as próximas versões.

## Jogos relacionados

- [Bastião 3D](https://github.com/gabrielaraujo-eng/bastiao-3d)
- [SuperMauricio](https://github.com/gabrielaraujo-eng/super-mauricio)
- [Clicker](https://github.com/gabrielaraujo-eng/clicker)
- [Xadrez](https://github.com/gabrielaraujo-eng/xadrez)
- [Cassino Pixel](https://github.com/gabrielaraujo-eng/cassino-pixel)
- [5h no Banheiro](https://github.com/gabrielaraujo-eng/5h-no-banheiro)

## Créditos

Criado por **Gabriel Lúcio de Araújo**. A versão publicada no Arcade Gabriel é a referência funcional desta separação. Os créditos e links do autor também estão disponíveis dentro do jogo.
