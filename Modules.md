


# Conceito de módulos
O Wuu possui um conceito de boas práticas ao programar e organizar o projeto. Por isso definimos uma estrutura básica para os módulos, podendo ser modificada em versões futuras.

### Estrutura de pastas
	Wuu/
	 |- ... # Outras pastas do sistema
	 |- Modules/ # Pasta de módulos
		 |- ...
		 |- MeuModulo/ # Estrutura básica
			 |- MeuModulo.class.php
			 |- MeuModulo.init.php
			 |- MeuModulo.routes.php
			 |- ...
	index.php

## Criando um módulo
O *Wuu* tem um sistema automático de inclusão de arquivos, e para os módulos a ordem de inclusão é como mostrada no exemplo acima
###### Ordem de inclusão
	Modulo.class.php 	# Classe mãe
	Modulo.init.php 	# Config. iniciais
	Modulo.routes.php 	# Informações de rotas

Para criar um módulo basta criar uma pasta com o nome do seu módulo dentro do diretório <code>Wuu/Modules/</code>
É importante lembrar que o **nome** do módulo deve ser exatamente igual ao nome da pasta, dos aquivos *class*, *init* e *routes* e por fim o nome da classe mãe.  

> Parece difícil mas é só uma questão de organização que você vai entender rápido e vai facilitar a manutenção do código.

No exemplo vamos criar o modulo <code>Wuu/Modules/**www**</code> 

O arquivo *.class.php* deve conter a classe mãe responsável em controlar as requisições das rotas e etc.
##### *.class.php*
	class www{
		public static $name;
		public function home(){
			echo "Welcome to ".self::$name;
		}
	}
O arquivo *.init.php* é aonde você configura a sua aplicação antes de iniciar as rotas.

##### *.init.php*
	www::$name="Wuu PHP";
Por fim o .routes.php é responsável por configurar as rotas.
##### .routes.php
	Router::$class = "www"; # Nome da classe onde vão estar os métodos
	Router::get('/', "home"); # Metodo www::home() 

Agora é só abrir o navegador e acessar o endereço onde sua aplicação está rodando para ver o resultando.
###### localhost/
	Welcome to Wuu PHP

Módulo criado acima disponível para exemplo <a href="https://github.com/wuster-me/wuuPHP/tree/master/Wuu/Modules/www">aqui.</a>