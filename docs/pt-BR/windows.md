# Windows

[English](../en/windows.md) · **Português (Brasil)**

Windows 10 ou 11, x64. O instalador coloca o app **FCKHASH STRATUM**, com o servidor dentro.

## Instalar

1. Baixe
   [fckhash-stratum-app_0.1.0-beta.2_x64-setup.exe](https://github.com/fearke85/fckhash-stratum/releases/download/v0.1.0-beta.2/fckhash-stratum-app_0.1.0-beta.2_x64-setup.exe).
2. Execute. O Windows pode mostrar **O Windows protegeu o computador**, porque esta versão de teste
   não é assinada: clique em **Mais informações** e depois em **Executar assim mesmo**.
3. O instalador é para o seu usuário e não pede administrador. Ele instala o runtime WebView2
   quando o Windows não tem.

## Primeira vez

Abra **FCKHASH STRATUM** no menu Iniciar e siga o [guia de instalação](setup.md). O app roda o
servidor enquanto a janela está aberta e o desliga quando você fecha. Na primeira vez que o
servidor escuta, o Firewall do Windows pergunta se deve permitir: permita em **redes privadas**,
para as rigs alcançarem as portas `3333` (TCP, e UDP quando uma rig usa QUIC) e `4457`.

Os seus dados (configuração, chave de escrow, histórico) ficam em
`%APPDATA%\fckhash-keryx-stratum`. Faça backup da pasta `escrow`.

## Atualizar e remover

Rode o instalador novo por cima do antigo; os dados ficam. Para remover, use **Configurações →
Aplicativos**. A pasta de dados fica: apague você mesmo quando não precisar mais da chave de
escrow.
