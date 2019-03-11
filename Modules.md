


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
