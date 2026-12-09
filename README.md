# Loja de apps do Vitor para o Umbrel

Apps próprios para o umbrelOS, que instalam pela App Store como qualquer outro app.

| App | O que faz | Porta |
|---|---|---|
| **Lumen** | Galeria de fotos com backup automático do celular | 4700 |
| **Sonora** | Player de música com app Android e download para ouvir offline | 4600 |
| **Nimbus** | Seus arquivos no estilo Google Drive: pastas, envio, busca e lixeira | 4800 |

## Como adicionar a loja no Umbrel
1. Abra a **App Store** do Umbrel.
2. Clique nos **três pontinhos (⋯)** no canto de cima e escolha **Community App Stores**.
3. Cole o link abaixo e clique em **Add**:
   ```
   https://github.com/vitoralbert61-a11y/umbrel-app-store
   ```
4. Abra a **Vitor App Store** que vai aparecer e instale o app.

## Lumen
- As fotos ficam na pasta **Fotos** do app Arquivos.
- Endereço do app: `http://umbrel.local:4700`, ou `http://IP-do-Tailscale:4700` fora de casa.
- O app Android (backup automático) usa a mesma porta 4700.

### Se o Lumen já estava instalado "na mão" (com docker compose)
Antes de instalar pela loja, desligue a versão antiga pelo terminal do Umbrel:
```bash
cd ~/lumen && sudo docker compose down
```
As fotos continuam na pasta Fotos. Álbuns e favoritos são trazidos sozinhos da pasta antiga (`~/lumen-data`) na primeira vez que o app abre.

## Sonora
- As músicas ficam na pasta **Músicas** do app Arquivos.
- Endereço do app: `http://umbrel.local:4600`, ou `http://IP-do-Tailscale:4600` fora de casa.
- O app Android usa a mesma porta 4600 (não precisa mudar nada nele).
- **Usuários:** no primeiro acesso o Sonora pede para criar o **administrador** (ele fica com as playlists que já existiam).
  Para criar outras pessoas: círculo com a inicial (canto de cima) → **Usuários** → **Novo usuário**.
  Todos ouvem as mesmas músicas; cada um tem as próprias playlists, curtidas e histórico.

### Se o Sonora já estava instalado "na mão" (com docker compose)
Não precisa fazer nada: ao instalar pela loja, o Umbrel desliga a versão antiga sozinho (ela usava a mesma porta)
e traz a biblioteca e as playlists da pasta antiga (`~/sonora-data`). As músicas continuam na pasta Músicas.
Depois que tudo estiver funcionando, dá para apagar a versão antiga pelo terminal do Umbrel:
```bash
cd ~/sonora && sudo docker compose down
```

## Nimbus
- Os arquivos ficam na pasta **Drive** do app Arquivos, uma pasta para cada usuário (`Drive/<Nome>`).
- Endereço do app: `http://umbrel.local:4800`, ou `http://IP-do-Tailscale:4800` fora de casa.
- Na primeira vez, o Nimbus pede para criar a conta do administrador; os outros usuários são criados em Ajustes.
