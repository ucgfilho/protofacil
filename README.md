# ProtoFácil

O ProtoFácil é uma plataforma de prototipagem pensada para **co-designers idosos**. A proposta é apoiar pessoas idosas a expressarem e experimentarem ideias digitais, com uma interface que busca reduzir barreiras de uso e apoiar autonomia, inclusão e letramento digital.

## Por que existe

Ferramentas tradicionais de prototipagem costumam exigir familiaridade com interfaces e fluxos complexos. O ProtoFácil explora uma experiência de criação visual mais acessível para que pessoas idosas participem da concepção de soluções digitais, em vez de serem consideradas apenas usuárias finais.

O projeto está em desenvolvimento como Trabalho de Conclusão de Curso no contexto acadêmico da Universidade Estadual do Sudoeste da Bahia (UESB). A possibilidade de servir de base a futuros projetos de extensão e pesquisas ou TCCs é uma perspectiva de continuidade; este repositório não afirma a existência de parceria institucional formal para esses usos.

## O que a plataforma oferece

- Editor visual para compor protótipos com formas, textos, botões e campos.
- Operações para criar, mover, redimensionar, duplicar e remover elementos.
- Edição de propriedades visuais e organização em camadas.
- Projetos com telas e salvamento de protótipos.
- Interface em português e trabalho de acessibilidade documentado em [`docs/ACCESSIBILITY.md`](docs/ACCESSIBILITY.md).

O diferencial pretendido é combinar prototipagem visual com atenção às necessidades de participação de co-designers idosos. A proposta e as diretrizes de acessibilidade ainda precisam ser avaliadas com o público-alvo; não se afirma aqui validação, adoção ou resultados de impacto já demonstrados.

## Tecnologias e arquitetura

O repositório é um monorepo npm com API Express, frontend Vue 3 com Inertia e Vite, MariaDB, além dos pacotes internos de interface, editor e tipos compartilhados. Consulte [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) para a organização interna.

## Como executar

Pré-requisitos: Docker e Docker Compose.

```bash
git clone https://github.com/ucgfilho/protofacil.git
cd protofacil
cp .env.example .env
docker compose up -d --build
```

A aplicação fica disponível em `http://localhost:8000`. O Compose local também expõe o Vite HMR em `http://localhost:5174` e o Adminer em `http://localhost:8080`.

Com Node.js e npm instalados, os comandos úteis incluem:

| Comando | Descrição |
| --- | --- |
| `npm install` | Instala as dependências do monorepo |
| `npm run dev` | Inicia API e frontend em desenvolvimento |
| `npm run build` | Compila pacotes e aplicações |
| `npm run typecheck` | Verifica tipos nos workspaces |
| `npm test` | Executa os testes configurados nos workspaces |

## Participação e contribuições

Relatos de problemas, sugestões de acessibilidade e propostas de melhoria podem ser registrados como [issues](https://github.com/ucgfilho/protofacil/issues). Antes de abrir uma alteração maior, descreva a proposta em uma issue para facilitar a conversa sobre escopo e contexto acadêmico. Ao contribuir, preserve atribuições e indique claramente a origem de código, imagens, fontes ou outros materiais de terceiros. Contribuições aceitas serão distribuídas sob a licença MIT deste projeto; ao enviar uma contribuição, confirme que tem autorização para oferecê-la nesses termos.

## Licenciamento

O código e a documentação originais deste repositório são disponibilizados sob a licença [MIT](LICENSE), com copyright de Ubirajara Cardoso Gondim Filho. Isso permite uso, modificação e redistribuição, inclusive comercial, desde que o aviso de copyright e o texto da licença sejam preservados. Dependências de terceiros mantêm suas próprias licenças e avisos; a licença MIT do ProtoFácil não as substitui.

Essa licença não se estende a imagens ou outros materiais de terceiros encontrados ou carregados pela aplicação. A busca de imagens externas pode ser usada na criação de protótipos, mas a licença do ProtoFácil não concede direitos sobre essas imagens. Antes de compartilhar ou redistribuir um protótipo que as contenha, verifique os direitos e as permissões aplicáveis. A disponibilidade de uma imagem no Pinterest não significa, por si só, que ela esteja livre para reutilização.
