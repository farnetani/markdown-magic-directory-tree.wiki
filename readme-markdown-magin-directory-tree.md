## markdown-magin-directory-tree
- Injetando a estrutura de diretório da sua App dentro do README.markdown-magic-directory-tree

- Um plugin que simplesmente lista a estrutura de diretórios do seu projeto para dentro do seu README.md (fantástico):

	Fonte-Oficial:
	<https://www.npmjs.com/package/markdown-magic-directory-tree>
	<https://github.com/camacho/markdown-magic-directory-tree>

	Fork-Meu:
	<https://github.com/farnetani/markdown-magic-directory-tree>

	```
	npm i markdown-magic markdown-magic-directory-tree --save-dev
	```

Funcionamento:

1. Abrir o arquivo readme.md e inserir as seguintes marcações abaixo:


```
## Diretório da Aplicação:

<!-- AUTO-GENERATED-CONTENT:START (DIRTREE:dir=./) -->

<!-- AUTO-GENERATED-CONTENT:END -->

```

Nota-se que em ./ é a amarração que se faz com o arquivo de script que irá gerar, ou seja, se você quiser gerar apenas o conteúdo da pasta src, você deverá alterar para ./src e lá no script deverá estar amarrado também essa pasta.

Depois gerar o codigo: **doc-directory-create.js** na raiz do projeto:

```js
const fs = require('fs')
const path = require('path')
const markdownMagic = require('markdown-magic')

const config = {
  transforms: {
    DIRTREE: require('./doc-directory-tree.js')
  }
}

const markdownPathFull = path.join('./', 'README.md')
markdownMagic(markdownPathFull, config)

const markdownPath = path.join('./src', '../README.md')
markdownMagic(markdownPath, config)

```

Depois gerar o código: **doc-directory-tree.js** na raiz do projeto:

```js
const path = require('path')
const { statSync } = require('fs')

const archy = require('archy')
const dirTree = require('directory-tree')

const defaults = {
  depth: Infinity,
  dir: '.',
  onlyDirs: false
}

const sortEntries = (a, b) => {
  if (a.type === 'directory' && b.type !== 'directory') return -1
  if (a.type !== 'directory' && b.type === 'directory') return 1
  return a.name.localeCompare(b.name)
}

const processNode = (node, ignore, options, depth = 0) => {
  if (
    ignore.indexOf(node.name) !== -1 ||
    depth > options.depth ||
    (options.onlyDirs && node.type !== 'directory')
  ) { return }

  const response = {
    label: `${node.name}${node.type === 'directory' ? '/' : ''}`
  }

  if (node.type === 'directory' && depth < options.depth) {
    depth++
    response.nodes = node.children
      .sort(sortEntries)
      .map(child => processNode(child, ignore, options, depth))
      .filter(child => !!child)
  }

  return response
}

module.exports = function DIRTREE (content, _options = {}, config) {
  const options = Object.assign({}, defaults, _options)

  const dir = path.resolve(path.dirname(config.originalPath), options.dir)

  const ignore = options.ignore || [
    '.git',
    '.gitkeep',
    '.gitignore',
    'node_modules'
  ]

  const tree = archy(processNode(dirTree(dir), ignore, options))

  return ['```', tree.trim(), '```'].join('\n')
}

```

Algumas opções onde se pode passar como parametro (&nomedoparametro=valor) diretamente no arquivo readme.md dentro do parenteses como parâmetro: **&depth=2&onlyDirs=true**

```
## Options

* **dir** - `process.cwd()` by default
* **ignore** - `['.git', '.gitkeep', '.gitignore', 'node_modules']` by default
* **depth** - `Infinity` by default (how deep in the tree to traverse)
* **onlyDirs** - `false` by default (how mnuch t)

Exemplo de uso: passando o parametro depth=100 e onlyDirs=true

<!-- AUTO-GENERATED-CONTENT:START (DIRTREE:dir=./src&depth=100&onlyDirs=true) -->

<!-- AUTO-GENERATED-CONTENT:END -->

```

Segue um **exemplo mais completo** do README.md inteiro:

```
## Estrutura de diretórios

<!-- AUTO-GENERATED-CONTENT:START (DIRTREE:dir=./&onlyDirs=true) -->
<!-- AUTO-GENERATED-CONTENT:END -->

## Estrutura de diretórios e arquivos

<!-- AUTO-GENERATED-CONTENT:START (DIRTREE:dir=./) -->
<!-- AUTO-GENERATED-CONTENT:END -->

## Estrutura de diretórios: src

<!-- AUTO-GENERATED-CONTENT:START (DIRTREE:dir=./src&depth=100&onlyDirs=true) -->
<!-- AUTO-GENERATED-CONTENT:END -->

## Estrutura de diretórios e arquivos: src

<!-- AUTO-GENERATED-CONTENT:START (DIRTREE:dir=./src) -->
<!-- AUTO-GENERATED-CONTENT:END -->

```

## Facilitando a execução do comando para sempre atualizar o README.md

Basta irmos no arquivo package.json e criarmos a linha em scripts:

```js
"scripts": {
	"docs-diretorio": "node ./doc-directory-create.js"
}
```

Para rodar o comando é só executar:

```
npm run docs-diretorio
```

Pronto, seu README.md sempre conterá a estrutura de arquivos documentada.

**Se você gostou da dica, dá um like aí na ESTRELINHA, valeu!!!**

Att.,

**Arlei F. Farnetani Junior**
CEO - Farsoft Systems
