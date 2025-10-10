# Currículo deployado com docker


## Clonar Repo

git clone https://github.com/julia-lika/deploy-docker-curriculo

## Cria a venv e ativa ela
python3 -m venv .venv
source .venv/bin/activate

## Instala as dependências
python3 -m pip install -r requirements.txt

## Montar a imagem
docker build -t curriculo .

## Para rodar a imagem
docker run -d -p 8080:80 curriculo

## Vídeo 
https://drive.google.com/file/d/1xcGRSlHou_0MTBP1IOBso6VE1nL8tFLs/view?usp=drive_link
