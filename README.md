# GameSwap
## Compre, Revenda e Troque jogos.

Projeto de conclusão do curso APZ+ TEAIG - IEFP




### Executar servidor:

	php -S localhost:8000 -t public public/index.php



### Teste de conexão da DB:

	php test_connection.php



### Importar algum jogo da Steam:

	1. Abrir a pagina de um jogo na loja Steam
	2. Copiar numeração na URL que fica após o "app/"
		Ex: https://store.steampowered.com/app/2698940/The_Crew_Motorfest/
		Copia o 2698940
	3. Abra o arquivo test_game.php
	4. Localize na linha 10 "$game = Game::getOrFetch(3393280);"
	5. Substitua o número entre parênteses () pelo numero do AppID que copiaste
	6. Salve o arquivo e execute no terminal o seguinte comando:
		php test_game.php
	7. Se retornar um array de dados do jogo, significa que os dados foram 
	   importados com êxito.```
