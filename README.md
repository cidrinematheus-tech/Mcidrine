# Monitoramento WebCam

## Publicar no GitHub Pages

1. Crie um repositório no GitHub.
2. Envie o arquivo `index.html` para a raiz do repositório.
3. Abra **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Escolha a branch `main` e a pasta `/ (root)`, depois salve.
6. Aguarde a publicação e abra o endereço HTTPS gerado pelo GitHub Pages.

Abra o mesmo endereço no computador e no iPhone. No computador, ative a câmera e use o código exibido. No iPhone, escolha a opção de visualização e informe o código.

## Observações

- O computador precisa permanecer ligado, conectado à internet e com a página aberta.
- O acesso à câmera exige HTTPS e permissão do navegador.
- A transmissão usa PeerJS/WebRTC e o serviço público de sinalização PeerServer. Algumas redes podem exigir infraestrutura TURN para atravessar NAT/firewalls.
- Use um código difícil de adivinhar. Esta versão não tem autenticação de conta nem gravação.
