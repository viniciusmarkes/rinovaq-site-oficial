# RINOVAQ — Site oficial

Site institucional responsivo apresentando a marca, a assistente Akemi e o buscador.

## Publicar como um segundo serviço no Render
O buscador atual permanece no serviço Web Service `rinovaq`. Para publicar este site institucional sem substituir o buscador:

1. Envie esta pasta para o repositório GitHub como `site-oficial`.
2. No Render, escolha **New → Static Site** e conecte o mesmo repositório.
3. Configure **Root Directory** como `site-oficial`.
4. Deixe **Build Command** vazio e informe **Publish Directory** como `.`.
5. Crie o Static Site.

O botão de acesso já aponta para `https://rinovaq.onrender.com`.
Depois, conecte seu domínio próprio nas configurações do novo Static Site.

Este site não usa chaves de API nem precisa de arquivo `.env`.
