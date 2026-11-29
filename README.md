# Loja de apps do Vitor para o Umbrel

Apps próprios para o umbrelOS, que instalam pela App Store como qualquer outro app.

| App | O que faz | Porta |
|---|---|---|
| **Lumen** | Galeria de fotos com backup automático do celular | 4700 |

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
