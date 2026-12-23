# Guia do Chefe — atualizações

## 🆕 Programa novo para Windows 10/11 (janela do sistema online)

**[Instalar-Guia-do-Chefe.exe](https://raw.githubusercontent.com/segprofab-sudo/guia-do-chefe-atualizacoes/main/Instalar-Guia-do-Chefe.exe)** (menos de 1 MB)

O Guia do Chefe agora é **só online**. Este instalador coloca no computador um atalho que abre o sistema numa janela própria,
usando o Microsoft Edge do Windows (sempre atualizado pelo próprio Windows). Os dados são os mesmos do celular e do tablet.
Precisa de internet. Não pede senha de administrador do computador.

---

Atualizadores do **programa antigo, sem internet** (programa instalado / pendrive). A **1.58.0 é a última**: depois dela o programa antigo não recebe mais novidades do GEMAR Atalaias do Sul 313/RS.

## ⬇️ Baixar o atualizador (sempre a versão mais nova)

**[Atualizar-Guia-do-Chefe.exe](https://raw.githubusercontent.com/segprofab-sudo/guia-do-chefe-atualizacoes/main/Atualizar-Guia-do-Chefe.exe)** — versão atual: **1.58.0** (cerca de 10 MB)

1. Baixe o arquivo acima.
2. Dê dois cliques. Ele acha o Guia do Chefe instalado, fecha o programa com segurança (salvando os dados) e troca só os arquivos do programa.
3. Dados, usuários, senhas e backups continuam como estão. Se algo falhar, ele volta sozinho para a versão anterior.

- Serve para qualquer instalação a partir da **1.9.7**, inclusive no pendrive (escolha a pasta do programa).
- Se o Windows avisar "o Windows protegeu o computador", clique em **Mais informações → Executar assim mesmo** (o arquivo não tem assinatura digital paga).
- Computador novo (sem o Guia do Chefe) usa o instalador completo.
- Versões anteriores: pasta [`versoes/`](versoes/).

## Atualização automática

Com internet, o próprio programa avisa quando há versão nova (pé do menu → **Versão** → **Baixar e atualizar**),
baixa daqui e confere o arquivo pelo SHA-256 publicado no [`versao.json`](versao.json) antes de abrir.

Este repositório guarda **somente** os atualizadores e o `versao.json`. Não há código-fonte, dados do grupo nem senhas aqui.
