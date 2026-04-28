---

```markdown
# 🚀 Guia de Deploy e Configuração de Serviços (Systemd)

Este guia documenta o passo a passo para configurar a aplicação Python (Lotofácil) e o túnel do Cloudflare para rodarem continuamente em segundo plano no Linux (Debian/Ubuntu) utilizando o gerenciador de serviços **systemd**.

Isso garante que a aplicação não dependa de uma sessão de terminal ativa (substituindo o uso do `nohup`) e reinicie automaticamente em caso de falha ou reinicialização do servidor.

## 📋 Pré-requisitos

- Acesso root ou privilégios `sudo` no servidor.
- Ambiente virtual Python (`venv`) configurado com as dependências do projeto instaladas.
- Cloudflared instalado no servidor.

---

## 🛠️ Passo 1: Configurar o Serviço do App Python

Vamos criar um arquivo de unidade (Unit File) para que o sistema operacional gerencie nossa aplicação.

1. Crie e abra o arquivo de configuração do serviço:
   ```bash
   sudo nano /etc/systemd/system/lotofacil-app.service
   ```

2. Cole a configuração abaixo. **Atenção aos caminhos absolutos**: certifique-se de que os diretórios `/root/lotofacil-website` e `/root/venv/` correspondem exatamente ao local do seu projeto e ambiente virtual.

   ```ini
   [Unit]
   Description=Lotofacil Website App
   After=network.target

   [Service]
   User=root
   WorkingDirectory=/root/lotofacil-website
   # Executa o Python de dentro do ambiente virtual (venv)
   ExecStart=/root/venv/bin/python /root/lotofacil-website/app.py
   Restart=always
   RestartSec=5

   [Install]
   WantedBy=multi-user.target
   ```

3. Salve e saia do editor (`Ctrl+O`, `Enter`, `Ctrl+X`).

---

## ☁️ Passo 2: Configurar o Serviço do Cloudflare Tunnel

Agora, faremos o mesmo para o túnel do Cloudflare, garantindo que ele exponha o site para a internet de forma confiável.

1. Crie e abra o arquivo do serviço:
   ```bash
   sudo nano /etc/systemd/system/cloudflared-tunnel.service
   ```

2. Cole a seguinte configuração (verifique se o caminho do executável `cloudflared` está correto usando o comando `which cloudflared`):

   ```ini
   [Unit]
   Description=Cloudflare Tunnel
   After=network.target

   [Service]
   User=root
   ExecStart=/usr/local/bin/cloudflared tunnel run
   Restart=always
   RestartSec=5

   [Install]
   WantedBy=multi-user.target
   ```

3. Salve e saia do editor.

---

## ⚙️ Passo 3: Ativar e Iniciar os Serviços

Sempre que criamos ou alteramos um arquivo no `/etc/systemd/system/`, precisamos avisar o sistema.

1. Recarregue os daemons do systemd:
   ```bash
   sudo systemctl daemon-reload
   ```

2. Habilite os serviços para que eles iniciem automaticamente toda vez que o servidor for reiniciado (boot):
   ```bash
   sudo systemctl enable lotofacil-app
   sudo systemctl enable cloudflared-tunnel
   ```

3. Inicie os serviços agora:
   ```bash
   sudo systemctl start lotofacil-app
   sudo systemctl start cloudflared-tunnel
   ```

---

## 🔍 Passo 4: Como Monitorar e Ver os Logs

Como os aplicativos agora rodam em background pelo sistema, você não usa mais o `nohup.out`. Use os comandos abaixo para gerenciá-los:

### Verificar se estão rodando (Status)
Mostra se o serviço está ativo (verde) ou se deu erro, além de mostrar as últimas linhas de log. Para sair da tela, aperte a letra `q`.
```bash
sudo systemctl status lotofacil-app
sudo systemctl status cloudflared-tunnel
```

### Ver os Logs ao vivo (Em tempo real)
Substitui o comportamento de olhar o terminal para ver "prints" ou erros do Python e do Cloudflared. Para sair, aperte `Ctrl + C`.
```bash
# Logs do Python
sudo journalctl -u lotofacil-app -f

# Logs do Cloudflare
sudo journalctl -u cloudflared-tunnel -f
```

### Reiniciar ou Parar os serviços
Se você atualizar o código fonte do Python, precisará reiniciar o serviço para as mudanças terem efeito:
```bash
sudo systemctl restart lotofacil-app
```

Para parar o sistema temporariamente:
```bash
sudo systemctl stop lotofacil-app
```
```