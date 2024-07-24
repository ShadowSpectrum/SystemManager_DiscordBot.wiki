# Criando uma aplicação no Discord.dev
Antes de mais nada é necessário criar uma aplicação no portal de desenvolvedores do discord para receber a lógica. Ele precisa das seguintes permissões:

![Captura de tela 2024-07-23 205347](https://github.com/user-attachments/assets/39c1bf6f-9ab1-470a-be45-d16db27cd3f1)
![Captura de tela 2024-07-23 205431](https://github.com/user-attachments/assets/5038789a-dc75-4168-bd3c-a1cd3c2e61f5)
![Captura de tela 2024-07-23 205306](https://github.com/user-attachments/assets/5dabbfb8-3b51-43bd-af86-bda899e4bbf2)

# Integrando aplicação e lógica
Após criar sua aplicação no portal, é necessário linkar a lógica ao sistema usando o token da aplicação. Ele pode ser obtido na aba "Bot" de sua aplicação discord:

![Captura de tela 2024-07-23 205448](https://github.com/user-attachments/assets/5e875985-242c-4cc2-9a3b-1800eaef6d44)

Ele pode ser visto apenas uma vez, caso o perca deverá gerar um novo com o botão da imagem. Lembre-se que esse código faz o controle de seu bot, então ele não deve ser divulgado!

Após obter o código edite o arquivo "main.py" e coloque o token na última linha, entre as aspas.

![Captura de tela 2024-07-23 211627](https://github.com/user-attachments/assets/63d9f449-5eec-4d8c-b419-7789eb7c6935)

# Usando a aplicação:
## Inicializando o BOT
Coloque os arquivos em uma pasta no servidor, o servidor deve ter o Python3 e a biblioteca discord.py instalados. 
Dentro da pasta, execute o arquivo "Main.py" com o comando `python3 main.py`

ATENÇÃO: Na primeira execução, o sistema vai gerar um banco de dados SQlite3, encerrar o processo antes de finalizar pode causar problemas de Execução!
![2024-07-23_21h57_35](https://github.com/user-attachments/assets/5081bbf0-76f2-4c77-9ed9-4729a07a26eb)

