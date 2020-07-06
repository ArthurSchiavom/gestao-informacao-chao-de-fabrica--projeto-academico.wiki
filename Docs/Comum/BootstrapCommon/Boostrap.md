# US1006
=======================================


# 1. Requisitos

O Gestor de Projeto pretende que o programa preencha a base de dados com dados relativos a alguns produtos.

![SSD](Assets\US1006\US1006_SSD.png)

# 2. Análise

## Seleção de dados
Foram consideradas as opções de ler a informação a carregar para a base de dados a partir de um ficheiro ou ter a informação diretamente no programa. 
Foi optado fazer através de um ficheiro, porque, apesar de ser apenas para efeitos de demonstração da aplicação, é uma funcionalidade comum a dois use cases.

Um produto é caracterizado pelos seguintes valores:
* Código ùnico - Único
* Código Comercial - Único
* Descrição Breve - Máximo de 30 palavras
* Descrição Completa - Não é vazia
* Unidade - É especificada
* Categoria - É especificada
* Ficha de Produção - opcional

## Testes unitários

Código único deve ser único
Código Comercial deve ser único
Descrição Breve deve ter no máximo de 30 caractéres
A Ficha de Produção é opcional
A Descrição Completa é especificada
A Unidade é especificada
A Categoria é especificada


# 3. Design

Classe do domínio:  Produto
Controlador: RegistarProdutoController
Repositório: ProdutoRepository

## 3.1. Realização da Funcionalidade

*Nesta secção deve apresentar e descrever o fluxo/sequência que permite realizar a funcionalidade.*

## 3.2. Diagrama de Classes

*Nesta secção deve apresentar e descrever as principais classes envolvidas na realização da funcionalidade.*

## 3.3. Padrões Aplicados

* Repository Pattern - Para abstrair o sistema de persistência de objetos, facilitando a implementação com diferentes tecnologias.
* Observer Pattern - Para registar utilizadores
* Builder - Para construir uma string de maneira eficiente
* Command - Para implementar a ação de cada bootstrapper
* Service - Para autenticar um utilizador
* Polymorphism - Para criar um tipo especifico de bootstrapper para users
* Dependency inversion - No BaseBootstrapper os bootstrappers são utilizados como ExtendedAction
* Template method - UI


## 3.4. Testes 
*Nesta secção deve sistematizar como os testes foram concebidos para permitir uma correta aferição da satisfação dos requisitos.*

**Teste 1:** Verificar que não é possível criar uma instância da classe Exemplo com valores nulos.

	@Test(expected = IllegalArgumentException.class)
		public void ensureNullIsNotAllowed() {
		Exemplo instance = new Exemplo(null, null);
	}

# 4. Implementação

*Nesta secção a equipa deve providenciar, se necessário, algumas evidências de que a implementação está em conformidade com o design efetuado. Para além disso, deve mencionar/descrever a existência de outros ficheiros (e.g. de configuração) relevantes e destacar commits relevantes;*

*Recomenda-se que organize este conteúdo por subsecções.*

# 5. Integração/Demonstração

*Nesta secção a equipa deve descrever os esforços realizados no sentido de integrar a funcionalidade desenvolvida com as restantes funcionalidades do sistema.*

# 6. Observações

*Nesta secção sugere-se que a equipa apresente uma perspetiva critica sobre o trabalho desenvolvido apontando, por exemplo, outras alternativas e ou trabalhos futuros relacionados.*



