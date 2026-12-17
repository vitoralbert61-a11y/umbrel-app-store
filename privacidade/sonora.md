# Política de privacidade do Sonora

*Última atualização: 17 de dezembro de 2026*

O Sonora é um player de música para servidores caseiros (como o Umbrel). Ele foi feito por **Vitor Hugo Alberti Ribeiro**, desenvolvedor independente. Esta página explica quais dados o app usa e onde eles ficam.

## Resumo

- **O desenvolvedor não recebe nenhum dado seu.** O app não tem servidor do desenvolvedor, anúncios, rastreamento nem ferramentas de análise.
- O app conversa **só com o servidor Sonora que você mesmo configurar** (por exemplo, o seu Umbrel em casa).
- No **modo demonstração**, o app não se conecta a servidor nenhum: tudo fica no seu celular.

## Dados que ficam no seu servidor

Quando você usa o seu próprio servidor Sonora, ficam guardados **nele** (e não com o desenvolvedor):

- nome, nome de usuário e senha da sua conta (a senha é guardada embaralhada, com *scrypt*);
- suas playlists, músicas curtidas, histórico de reprodução e buscas recentes;
- as músicas e capas da biblioteca.

Quem controla esse servidor é você ou o administrador da sua casa. A conexão entre o app e o servidor acontece direto na sua rede ou na sua VPN (por exemplo, Tailscale).

## Dados que ficam no seu celular

- o endereço do servidor e o login (cookie de sessão);
- uma cópia da biblioteca e das playlists, para o app abrir rápido e funcionar sem internet;
- as músicas que você baixar para ouvir offline;
- suas preferências (tema, equalizador, transição entre músicas);
- no modo demonstração: as playlists e curtidas criadas na demonstração.

Tudo isso é apagado ao desinstalar o app. Os downloads também podem ser apagados em **Menu → Servidor → Apagar todos os downloads**, e os dados da demonstração em **Menu → Sair da demonstração**.

## Permissões do Android

- **Internet e estado da rede:** para falar com o seu servidor e reconectar quando a rede muda.
- **Notificações e serviço em primeiro plano (mídia):** para mostrar o player na notificação e continuar tocando com a tela desligada.
- **Ajustes de áudio:** para o equalizador.
- **Seleção de arquivos:** só quando o administrador escolhe músicas do celular para enviar ao servidor. O app só lê os arquivos que você escolher.

## Compartilhamento

O Sonora não vende, não compartilha e não envia seus dados a terceiros.

## Excluir a sua conta e os seus dados

As contas do Sonora existem só no servidor de quem usa o app, então o desenvolvedor não tem como acessá-las nem apagá-las.

- **Se você é usuário de um servidor:** peça ao administrador. Ele apaga a conta em **Menu → Usuários → (nome da pessoa) → Apagar usuário**, e com ela somem as suas playlists, curtidas e histórico.
- **Se você é o administrador:** apague os usuários pelo mesmo caminho. Para apagar tudo, desinstale o Sonora do seu servidor (no Umbrel, a desinstalação apaga os dados do app).
- **No celular:** use **Sair** (ou **Sair da demonstração**) e desinstale o app.

## Crianças

O Sonora não é direcionado a crianças e não coleta dados de ninguém.

## Contato

Dúvidas sobre esta política: **vitoralbert61@gmail.com** ou pelas [issues deste repositório](https://github.com/vitoralbert61-a11y/umbrel-app-store/issues).

Se esta política mudar, a nova versão será publicada nesta mesma página, com a data atualizada.
