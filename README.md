# Projeto DevOps: gustavob

Site: https://gubatso.github.io/projeto_devOps_GustavoB/ (status em /status.html)
Imagem: ghcr.io/gubatso/projeto_devops_gustavob

## O fluxo completo
Quando faço um push na main, o CI roda os testes e constrói a imagem para conferir se está tudo certo.
O fluxo "Publicar site com status" roda os testes de novo e, se passarem, publica o site e o status.html.
Quando crio uma tag como v1 e envio com git push origin v1, o fluxo "Publicar imagem" testa e publica a imagem no ghcr.io.
A versão da tag entra na imagem pelo --build-arg, vira APP_VERSION e aparece no campo versao do /saude.
Depois é só fazer docker pull e docker run da tag que eu quero, e a API responde no curl.

## Linha do tempo
- v1: primeira imagem publicada, com a API respondendo "versao":"v1" na porta 5007.
- v2: mudei a porta do app.run para 5008. Todos os testes passaram, mas o contêiner parou de responder, porque o -p mapeava a 5007.
- v3: voltei o serviço para a v1 em uns 10 segundos e depois desfiz a mudança com git revert, publicando a v3 com a porta certa.

## O que os testes não pegaram
Os testes usam o test_client do Flask, que chama a API sem abrir a porta de rede, então a porta errada passou despercebida.
Para pegar isso, eu subiria o contêiner no pipeline, com o mesmo -p 5007:5007, e faria um curl no /saude antes de publicar a imagem. Se não responder, o fluxo falha.

## Quem fez o quê
Aluno A (Gustavo, GuBatso): fiz o trabalho sozinho. Como aluno A, troquei o pages.yml para rodar os testes antes de publicar e gerar o status.html, conferi que a imagem já estava pública no ghcr.io e fiz o rollback no repositório com git revert, publicando a v3. Variação: gustavob, "Olá da API do Gustavo", porta 5007.

Aluno B (Gustavo, GuBatso): como aluno B, adicionei o ARG e o ENV no Dockerfile, criei o fluxo publicar-imagem.yml, publiquei a v1 e simulei a falha mudando a porta para 5008 na v2. Também detectei o problema pelo docker logs e fiz o rollback operacional voltando para a v1.