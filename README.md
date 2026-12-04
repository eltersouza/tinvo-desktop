<div align="center">

<a href="https://tinvo.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-dark.svg">
    <img src=".github/assets/logo.svg" alt="Tinvo" height="72">
  </picture>
</a>

### Fale o que você está fazendo. O Tinvo monta o seu timesheet.

O app de bandeja do Windows e de barra de menus do Mac que transforma o seu dia em horas registradas,<br>sem abrir ticket e sem preencher planilha.

[**Baixar a última versão**](https://github.com/eltersouza/tinvo-desktop/releases/latest) · [Conhecer o Tinvo](https://tinvo.io) · [Abrir o web app](https://app.tinvo.io)

![Versão](https://img.shields.io/github/v/release/eltersouza/tinvo-desktop?label=vers%C3%A3o&color=4F46E5)
![Plataformas](https://img.shields.io/badge/Windows%20%7C%20macOS-17172B?label=plataformas)
![Beta](https://img.shields.io/badge/status-beta-818CF8)

</div>

---

<p align="center">
  <img src=".github/assets/painel-claro.png" alt="Painel do Tinvo no tema claro, com a atividade em andamento e a lista de hoje" width="360">
  &nbsp;&nbsp;
  <img src=".github/assets/painel-escuro.png" alt="Painel do Tinvo no tema escuro" width="360">
</p>

## O que é o Tinvo

O Tinvo é para quem faz muito trabalho que nunca vira ticket: o arquiteto que cobre DevOps, o dev que apaga incêndio, o consultor que precisa prestar contas das horas.

Quando você começa algo, aperta um atalho e fala, por exemplo: _“agora estou criando variáveis de ambiente para o checkout, a pedido do João”_. O Tinvo transcreve, entende a atividade, o projeto, quem pediu e o tipo de trabalho, e marca o horário de início. Quando você começa a próxima coisa, a anterior se encerra sozinha.

No fim do dia ou da semana, o histórico está organizado no [web app](https://app.tinvo.io), com as horas por projeto, cliente e categoria, pronto para revisar e exportar em CSV, Excel ou PDF.

## O Tinvo Desktop

Este repositório distribui o **app de desktop** do Tinvo, a forma mais rápida de registrar. Ele fica quietinho na bandeja do Windows ou na barra de menus do Mac e aparece só quando você chama.

### Um atalho, uma frase, uma entrada registrada

| | Windows | Mac |
| --- | --- | --- |
| Gravar de qualquer lugar | <kbd>Ctrl</kbd> <kbd>Shift</kbd> <kbd>G</kbd> | <kbd>⌥</kbd> <kbd>⇧</kbd> <kbd>G</kbd> |
| Abrir o painel | <kbd>Ctrl</kbd> <kbd>Shift</kbd> <kbd>Espaço</kbd> | <kbd>⌥</kbd> <kbd>⇧</kbd> <kbd>Espaço</kbd> |

Os atalhos podem ser trocados nas configurações. Prefere escrever? Digite uma linha como _“das 14h15 às 15h20, revisão do contrato”_ e aperte <kbd>Enter</kbd>.

<p align="center">
  <img src=".github/assets/painel-gravando.png" alt="Painel gravando: o Tinvo ouve o que você está fazendo" width="360">
  &nbsp;&nbsp;
  <img src=".github/assets/painel-registrado.png" alt="Entrada registrada com projeto, solicitante, categoria e horário de início" width="360">
</p>

### Discreto quando você está em reunião

No modo **Discreto**, o painel não abre: uma pílula pequena no canto da tela mostra que está gravando e confirma o que foi salvo.

<p align="center">
  <img src=".github/assets/pilula-gravando.png" alt="Pílula de gravação no modo Discreto" width="440"><br>
  <img src=".github/assets/pilula-salvo.png" alt="Pílula confirmando a entrada salva" width="440">
</p>

### Tudo o que cabe numa bandeja

- **Fale ou digite.** Reconhecimento de fala em português do Brasil, ou uma linha de texto.
- **A IA organiza.** Atividade, projeto, cliente, quem pediu, categoria e horário, a partir de uma frase.
- **Para sozinho.** A gravação termina depois de 5 segundos de silêncio, com sons de início e fim.
- **Funciona sem internet.** O que você falou ou digitou fica guardado no computador e é organizado quando a conexão volta.
- **Preenche buracos.** Intervalos sem registro aparecem na lista de hoje, com um botão para preencher.
- **“Ei, Tinvo” (beta).** Chame o app pela voz, sem tocar no teclado. A escuta da palavra acontece só no seu computador.
- **Tema claro e escuro.**
- **Atualiza sozinho.** O app avisa quando há uma versão nova.

<p align="center">
  <img src=".github/assets/configuracoes-sobre.png" alt="Configurações do Tinvo, aba Sobre" width="620">
</p>

## Download

Baixe sempre pela [página de releases](https://github.com/eltersouza/tinvo-desktop/releases/latest) ou pelo site [tinvo.io](https://tinvo.io).

| Sistema | Arquivo |
| --- | --- |
| Windows | [`Tinvo-windows-setup.exe`](https://github.com/eltersouza/tinvo-desktop/releases/latest/download/Tinvo-windows-setup.exe) |
| Mac com Apple Silicon (M1 ou mais novo) | [`Tinvo-mac-arm64.zip`](https://github.com/eltersouza/tinvo-desktop/releases/latest/download/Tinvo-mac-arm64.zip) |
| Mac com Intel | [`Tinvo-mac-x64.zip`](https://github.com/eltersouza/tinvo-desktop/releases/latest/download/Tinvo-mac-x64.zip) |

Para usar, entre com sua conta Google ou com um link enviado ao seu e-mail. O login acontece no navegador, e o app volta sozinho já conectado. Você testa por 7 dias sem informar cartão; os planos estão em [tinvo.io](https://tinvo.io).

### Aviso na instalação

O Tinvo está em **beta** e o instalador ainda não é assinado. O aviso do sistema é esperado e não indica problema com o arquivo:

- **Windows:** se aparecer “O Windows protegeu o computador”, clique em **Mais informações** e depois em **Executar assim mesmo**.
- **Mac:** descompacte o `.zip` e arraste o Tinvo para **Aplicativos**. Na primeira vez, clique com o botão direito no app, escolha **Abrir** e depois **Abrir** de novo. Se aparecer “não pode ser aberto”, vá em **Ajustes do Sistema → Privacidade e Segurança** e clique em **Abrir Mesmo Assim**.

## Privacidade

- O Tinvo só grava quando você aperta o atalho, clica no microfone ou diz “Ei, Tinvo”. Gravações sem fala não são enviadas.
- O áudio é descartado depois de virar texto. Ficam apenas o texto e a entrada de timesheet gerada a partir dele.
- O app não monitora tela, teclado, aplicativos nem sites.
- Nenhuma chave de serviço de IA fica no app: tudo passa pelo servidor do Tinvo.

## Sobre este repositório

Este repositório público serve apenas para distribuir os instaladores e as atualizações automáticas do Tinvo Desktop. O código-fonte do app é privado. Encontrou um problema ou tem uma sugestão? [Abra uma issue](https://github.com/eltersouza/tinvo-desktop/issues) aqui mesmo.

<div align="center">
  <br>
  <a href="https://tinvo.io"><img src=".github/assets/app-icon.png" alt="Tinvo" width="56"></a>
  <br>
  <sub>Feito no Brasil, em português.</sub>
</div>
