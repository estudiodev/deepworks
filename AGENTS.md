# AGENTS.md

## Propósito do projeto

Deepworks é um jogo web em primeira pessoa com mundo voxel, mineração, coleta de minério,
economia e progressão. O repositório usa TypeScript e uma arquitetura modular.

Não trate documentação narrativa, nomes anteriores de módulos ou listas de arquivos como contrato.
Antes de alterar o sistema, descubra a implementação atual no código, nos imports e nos testes.
Não implemente recursos descritos como futuros, fora de escopo ou opcionais sem solicitação.

## Stack e execução

- TypeScript estrito e módulos ES
- Vite para desenvolvimento e build
- Three.js para WebGL e renderização 3D
- Web Audio para efeitos sintetizados
- DOM e CSS para HUD e painéis
- npm como gerenciador de pacotes

Use os scripts declarados em `package.json` como fonte dos comandos disponíveis. O fluxo típico é
executar a aplicação em modo desenvolvimento e usar o build para validação completa.

## Descoberta da estrutura

Não assuma que diretórios, arquivos ou símbolos permanecem com os nomes mencionados em uma versão
anterior. Localize o código pela funcionalidade afetada:

- pesquise referências, imports, exports e símbolos relacionados;
- confira os manifests e configurações atuais;
- siga os pontos de entrada até os módulos utilizados pelo build;
- identifique testes, scripts e automações que realmente exercitam a alteração;
- confirme quais arquivos fazem parte da compilação antes de editar.

Não trate código em diretórios isolados da configuração de build como implementação ativa sem
verificar essa relação.

## Convenções de código

- Mantenha TypeScript estrito; evite `any`, casts desnecessários e weakening de tipos.
- Prefira constantes compartilhadas existentes a números mágicos repetidos.
- Preserve nomes e unidades já usadas no domínio: blocos, voxels, níveis, minério, mochila,
  depósito, mercado, profundidade e portais.
- Separe dados/simulação de apresentação quando possível:
  - mantenha regras de mundo independentes da representação quando a estrutura atual permitir;
  - mantenha renderização separada da lógica de estado;
  - mantenha entrada, UI e persistência fora das regras de domínio sem duplicação.
- Mudanças em geração procedural ou seed devem permanecer determinísticas quando reproduzibilidade
  fizer parte do contrato, e devem ser cobertas por uma verificação do projeto.
- Verifique a configuração de publicação antes de alterar a base ou os caminhos da aplicação.
- Siga o estilo existente: módulos ES, funções locais claras e código em português onde o domínio
  já está em português. Evite adicionar comentários óbvios.
- Novos arquivos devem respeitar o TypeScript, o `moduleResolution` e as bibliotecas definidas no
  projeto.
- Não introduza dependências sem necessidade clara. Alterações de dependência devem acompanhar
  `package.json` e `package-lock.json`.

## Jogabilidade e dados

Ao alterar sistemas de mundo, geração, física, interação, economia ou progressão:

1. Explique o efeito no loop principal.
2. Preserve limites físicos e invariantes dos dados envolvidos.
3. Verifique todas as dimensões ou modos afetados pelo fluxo.
4. Use entradas reproduzíveis quando o resultado depender de aleatoriedade.
5. Não compacte recursos distintos em uma única abstração apenas por conveniência.

## Interface e experiência

- HUD e painéis são HTML/DOM sobre canvas; mantenha elementos acessados por `id` compatíveis.
- Mudanças visuais devem preservar legibilidade em 1280×800 ou maior e em telas menores.
- Feedback de ações deve preferir combinações consistentes de som, partículas e texto/HUD.
- Descubra os controles atuais na implementação e preserve os existentes; atalhos novos devem ser visíveis na UI.
- Configurações locais podem ser persistidas em `localStorage`, mas devem falhar de forma segura
  quando o armazenamento estiver indisponível.

## Testes e validação

Use o menor conjunto de verificações que cubra o comportamento alterado:

- Para TypeScript ou arquitetura, execute o build declarado pelo projeto.
- Para interface, valide o comportamento no navegador em tamanho adequado ao fluxo afetado.
- Para mundo, raycast, mineração ou inventário, use o utilitário de playtest mais específico existente.
- Prefira ampliar uma verificação já usada pelo projeto a criar uma infraestrutura nova.
- Reporte testes executados e falhas ou validações impossíveis.

## Deploy

Consulte o workflow ativo antes de alterar o processo de build ou publicação. Não suponha que a
branch, a plataforma, os artefatos ou os diretórios publicados sejam permanentes.

Não faça commit de `node_modules/`, diretórios de build ou artefatos gerados, exceto quando houver
evidência no repositório de que esses arquivos fazem parte do fluxo versionado.

## Fluxo de trabalho para agentes

Antes de editar:

1. Localize os módulos e contratos diretamente afetados pela funcionalidade solicitada.
2. Identifique dependências locais e chamadas existentes antes de alterar APIs.
3. Faça alterações cirúrgicas; não misture correções não relacionadas.
4. Evite reverter mudanças não feitas por você.

Ao concluir:

1. Execute o menor conjunto relevante de builds e verificações.
2. Revise o diff final para arquivos gerados ou alterações acidentais.
3. Resuma o que mudou, os arquivos principais e a validação realizada.
