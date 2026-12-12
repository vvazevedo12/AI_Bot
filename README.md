🤖 Bot Classificador de Imagens – Discord

Um bot para Discord que utiliza inteligência artificial para analisar imagens enviadas pelos usuários e classificá-las automaticamente em três categorias: Doces, Salgados e Frutas.

📌 Sobre o Projeto

O objetivo deste projeto é desenvolver um bot capaz de identificar alimentos através de imagens. Basta enviar uma imagem em um canal do Discord, e o bot irá analisar seu conteúdo e retornar a categoria correspondente.

🍬 Categorias de Classificação

O bot possui três categorias principais:

🍬 Categorias de Classificação

🍰 Doces: Bolos, chocolates, doces, sobremesas, sorvetes e outros alimentos doces.

🍕 Salgados: Pizzas, hambúrgueres, salgadinhos, coxinhas, pastéis e outros alimentos salgados.

🍎 Frutas: Maçãs, bananas, uvas, morangos, laranjas e outras frutas.

⚙️ Funcionalidades

📷 Recebimento de imagens enviadas pelos usuários.

🧠 Análise e reconhecimento de imagens utilizando inteligência artificial.

🏷️ Classificação automática dos alimentos.

💬 Resposta diretamente no chat do Discord.


🚀 Como Funciona?
O usuário envia uma imagem no servidor do Discord.
O bot identifica que uma imagem foi enviada.
A imagem é processada por um modelo de inteligência artificial.
O modelo analisa o alimento presente na imagem.
O bot retorna a classificação correspondente:

🍬 Doces

🧂 Salgados

🍎 Frutas

🛠️ Tecnologias Utilizadas
Python: Linguagem de programação utilizada no desenvolvimento.
Discord.py: Biblioteca para integração com o Discord.
Inteligência Artificial: Responsável pelo reconhecimento e classificação das imagens.

📂 Estrutura do Projeto
text
discord-image-classifier/
│
├── bot.py
├── classifier.py
├── requirements.txt
├── .env
└── README.md
text
discord-image-classifier/
│
├── bot.py
├── classifier.py
├── requirements.txt
├── .env
└── README.md

📥 Instalação
Clone este repositório:
bash
git clone https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git

Entre na pasta do projeto:
bash
cd discord-image-classifier

Instale as dependências:
bash
pip install -r requirements.txt

Configure o token do seu bot do Discord no arquivo .env.
Execute o bot:
bash
python bot.py

🖼️ Exemplo de Utilização

Usuário envia:

Uma imagem de um bolo de chocolate.

Bot responde:

🍰 Categoria identificada: DOCES!

O alimento presente na imagem foi classificado como um doce.

🎯 Objetivo

Este projeto tem como objetivo explorar conceitos de inteligência artificial, visão computacional e integração com APIs, criando uma ferramenta interativa e divertida para a comunidade do Discord.

👨‍💻 Autor

Desenvolvido por Vinicius.

⭐ Se você gostou do projeto, deixe uma estrela no repositório!
