1) Baixe o cliente disponível nos releases
```
https://github.com/OpenSourceCommunityBrasil/Aegys-Acesso-Remoto/releases
```
2) Configure a conexão com o Servidor e idioma do acesso remoto:

![image](https://user-images.githubusercontent.com/26689802/178857315-a78f888c-73b2-4b03-8a47-b63d41bc651c.png)
![image](https://user-images.githubusercontent.com/26689802/178857323-6b65a0b7-7ab4-4641-9066-330b5cce2cc2.png)

⚠ Se caso você quiser usar um servidor próprio basta digitar o IP ou DNS dele na caixinha do servidor que vai conseguir conectar

3) Basta Aplicar e se tudo tiver corretamente configurado, deverá aparecer seu ID e senha na tela principal

## Alguns problemas e como resolver

"O antivírus reclamou de um arquivo aqui e meu aegys não abre"
- O executável RunAsSystem, que vai embarcado com a aplicação que é usado para resolver problemas de UAC no Windows, é o arquivo que os antivírus acusam como malicioso, basta permitir ele no antivírus e rodar novamente a aplicação que vai funcionar.

"Meu servidor não roda na porta `9092` o que fazer?"
- Precisa trocar a porta manualmente na uConstants e recompilar o cliente e servidor pra conseguir usar uma porta diferente.