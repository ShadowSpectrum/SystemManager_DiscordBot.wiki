O comandos abaixo devem ser usados com o prefixo "=".

## ds_cad:

Cadastra o id da Guilda(servidor do discord) na base de dados.

Syntaxe -> `=ds_cad nome_guilda`

Propriedades:                  
nome_guilda -> Nome para identificação do ID, não precisa ser exatamente o nome atual do servidor.

## gs_cad:

Cadastra o Game_Server e o linka ao cadastro da Guilda.

Syntaxe -> `=gs_cad nome_servidor caminho_compose nome_container`

Propriedades:                  
nome_servidor -> Nome para identificação do Game_Server, será usado para executar os procedimentos.
caminho_compose -> Rota para o arquivo docker-compose.yml (Ex: /opt/Apps/Teste)
nome_container -> Nome do docker container

## lst:

Retorna a lista com o nome de Game_Servers cadastrados para a guilda que originou a mensagem. Servidores de outras Guildas não serão listados!

Syntaxe -> `=lst`

## gsv:

Executa os procedimentos no container

Syntaxe -> `=gsv proc nome_servidor`

Propriedades:                  
proc -> Procedimento a ser executado. Procedimentos suportados:
 1. start -> Inicia o Container Parado
 2. stop -> Para o Container
 3. restart -> Reinicia o Container
 4. recreate -> Recria os containers a partir do arquivo docker-compose.yml
 5. teardown -> Para e remove os containers e as redes criadas pelo arquivo docker-compose.yml.

nome_servidor -> Nome de identificação do Game_Server cadastrado