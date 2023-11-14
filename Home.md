# Tutorial para utilização do Fluent 2 no React!

## Documentação de Referência:
- [Microsoft - Fluent 2](https://fluent2.microsoft.design/get-started/develop)
- [Fluent UI React v9](https://react.fluentui.dev/?path=/docs/concepts-developer-quick-start--page)

## Instalação:
1. Abrir o terminal no VS code:  
**Clique com o direito na pasta do app** e depois em **Abrir Terminal Integrado** ou atalho: **CTRL + '**

2. Instalar o pacote do Fluent UI com o seguinte comando:  
**npm install @fluentui/react-components**  

3. Adicionar o pacote como dependencia do projeto com o seguinte comando:  
**yarn add @fluentui/react-components**  
([Clique aqui](#erros) para ver como resolver possíveis erros e bugs.)

# Node.js

- Runtime de Javascript
- Biblioteca que pega códigos em Javascript e compila em C++
- Possibilita criar softwares Javascript no server side
- NPM: Gerenciadr de pacodes do Node.js

É necessário instalar o Node.js para utilizar o react.  
[Link para download do Node.js](https://nodejs.org/en/)

# React

- Biblioteca em javascript para desenvolvimento de apps front-end.
- SPA
- Baseado em componentes
- Mantido pelo Facebook

## Comandos npm para desenvolver em react com Vite

- **npm create vite@latest** = Cria uma nova apliacação  
- **npm i** = instala os pacotes do react na aplicação atual (pasta node_modules).  
-  **npm run dev** = Exeuta a aplicação.  

## Estrutura base

- **node_modules** = Dependências do projeto
- **public** = Assets estáticos
- **src** = Apps (componentes) e pasta assets
- **src/components** = Pasta onde ficam os componentes e apps criados.
- **src/app.jsx** = Componente principal da aplicação
- **src/main.jsx** = Arquivo de inicialização do React.

## ES7 React Snippets
- Extensão do VScode facilitadora, com preenchimento automático de códigos.
- **rafce** gera um trecho de cógido pronto para um componente.

## Componentes
- São criados na pasta **src/components**.
- Muito utilizados com Arrow Functions.
- Arquivo .jsx, código fica no return do componente.
- Cada componente possui apenas um elemento pai (tudo fica encapsulado dentro de uma tag só)
- { /\* Comentário aqui */ } = Comentário em arquivos .jsx

Exemplo de componente:
```react

const Componente = () => {

	return(
		<>
			<h2>Essa mensagem é exibida.</h2>
		</>
	)
}

export default Componente;
```

Após exportar o componente, é preciso importa-lo para utilização onde for utilizar, e a extensão dos arquivos .jsx pode ser omitida.  
É possível utilizar componentes dentro de outros componentes.  
Sintaxe de importação:

```
ìmport Componente from './components/Componente'
```

Após a importação do componente, ele pode ser utilizado como tags html, por exemplo:

```
<Componente/>
```

