# Rodando Docker sem sudo 

## Passo 1 -

* adicionar o grupo docker, caso ele ainda não exista (no meu caso ele já existe)
* adicionar o seu usuário (e qualquer outro que você queira) ao grupo do docker
* reiniciar o daemon: no meu caso o processo chama docker, mas em algumas versões de SO o nome é docker.io.

`sudo groupadd docker`
