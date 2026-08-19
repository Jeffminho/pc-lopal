# pc-lopal
repositório para armazenar os códigos da aula.

d 1

# Versionamento Semântico

### O número de versão de uma biblioteca JS segue o padrão chamado Versionamento Semântico.

# O que é e o que significa cada número?

* ## Major (Maior)
### Indica mudanças grandes e que quebram compatibilidade com versões anteriores.
###### Ex: 1.0.0, 2.0.0

* ## Minor (Menor)
### Indica adição de novas funcionalidades que mantêm a compatibilidade com versões anteriores.
###### Ex: 1.1.0, 1.2.0

* ## Patch (Correção)
### Indica a correção de bugs, ajustes ou melhorias que não afetam a compatibilidade.
###### Ex: 1.0.1, 1.0.2

# Quem decide a mudança e com base em quê?

### Quem decide o versionamento é o desenvolvedor ou a equipe responsável pela biblioteca. Eles fazem isso com base no tipo de alteração que aplicaram no código e em como afeta a compatibilidade.

d 2 

# dependencies e devDependencies

# Qual a diferença dos dois:
### No arquivo package.json a diferença está na importância do pacote.

* ## dependencies
### São essenciais para o funcionamento do software em produção

* ## devDependencies
### São usados apenas para construir, testar e desenvolver o código a partir da preferência do programador.

# Como decidir em qual grupo colocar uma biblioteca:

### Se um pacote for necessário para o código funcionar da maneira correta, ele é uma dependencies, pelo motivo de sem esse pacote, o código não funcionar corretamente.

### Se um pacote for uma preferência sua, onde você prefere usar tal pacote para produzir seu código devido a ser melhor para testar, melhor visualmente, ou preferência sua por qualquer outro motivo, é uma devDependencies.
###### Ex: chalk, vscode-pokemon

d 3

# A importância do ^ e ~ no package.json

## Explicação:
### No package.json, dentro do versionamento semântico, algumas versões, além dos números possuem os símbolos ~ ou ^ com suas utilidades e diferenças.

## ^ (Caret)
### O Caret, representado pelo símbolo "^" permite a atualização de patches e novas versões de minors, basicamente permitindo atualizar qualquer versão que não interfira a compatibilidade e o primeiro número diferente de zero.
###### ex: ^1.2.0, ^1.2.1, ^1.3.1

## ~(Tilde)
### O Tilde, representado pelo símbolo "~" permite apenas a atualização de patchs e bloqueia qualquer atualização de minor e major.

## Sem símbolo nenhum
### Caso não haja nenhum desses símbolos na versão, nenhuma atualização automática será permitida.

d 4

# CommonJS e Module ES

## Qual a diferença entre os dois?
### A diferença está na forma como o JS carrega e gerencia código. 

* ## CommonJS
 ### É síncrono, onde o programa pausa a execução, lê o arquivo dependente e só em seguida após terminar de carregar, roda a próxima linha de código.

 * ## Module ES
 ### É assíncrono, onde o programa carrega o arquivo em segundo plano enquanto você pode continuar a linha de código.

 ## O surgimento do CommonJS e do Module ES

 * ## CommonJS
 ### O CommonJS surgiu como uma iniciativa da comunidade para padronizar o JavaScript fora dos navegadores, permitindo criar aplicações de servidor no Node.js.
* ## Module ES
### O ES Module foi criado em 2015 pela padronização oficial da linguagem para unificar a importação de código tanto no navegador quanto no servidor.

## Como é a sintaxe de importação e exportação para cada um?

### No module você utiliza os códigos Import e From para importar, e para exportar usa Export e Const
### No common, você utiliza Const e Require para importar e para exportar usa module.exports.