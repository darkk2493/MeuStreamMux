# MeuStreamMux

Addon local 100% gratuito e portátil para Windows que junta **vídeos originais em alta qualidade (4K HDR / Dolby Vision / HEVC / AV1 / 1080p)** com **áudio dublado em Português (PT-BR)** de fontes compatíveis em tempo real via HLS no **Nuvio**.

[⬇️ Baixar a última versão (v1.4.0 — 100% Portátil para Windows)](https://github.com)

---

## Principais Recursos

* **100% Portátil (Zero instalação):** Já inclui `Node.js`, `FFmpeg` e `FFprobe` embutidos. Basta extrair o ZIP e rodar.
* **Qualidade de imagem intacta:** Faz o remux ao vivo sem reencodar o vídeo (`-c:v copy`), preservando 4K HDR10, Dolby Vision e 1080p originais.
* **Suporte Multi-Debrid:** Compatível com **TorBox (`[TB]`)**, **Real-Debrid (`[RD+]`)**, **AllDebrid (`[AD+]`)**, **Premiumize (`[PM+]`)** e **Debrid-Link (`[DL+]`)**.
* **Áudio PT-BR automático + Plano B com IPTV M3U (VOD):** Cruza os vídeos com addons de áudio dublado (como FenixFlix) e permite colar uma lista **M3U (VOD)** opcional como reserva de áudio em português.
* **Cache de 24 horas e baixa carga de CPU:** Reaproveita análises anteriores do FFprobe para carregamento rápido e faz cópia direta (`-c:a copy`) de faixas AAC estéreo compatíveis.
* **Sincronia inteligente:** Prioriza pares com diferença de duração (`diff`) de até 1 segundo e oferece ajuste fino manual (`-2.0s` a `+2.0s`) direto no painel.

---

## Como usar em 3 passos

1. **Baixe e extraia:**
   * Acesse a aba [**Releases**](https://github.com) e baixe o arquivo `MeuStreamMux-v1.4.0-Portatil-Windows.zip`.
   * Extraia a pasta completa para o seu PC (ex: `C:\MeuStreamMux`).
2. **Inicie o servidor:**
   * Dê dois cliques em `INICIAR.bat` e aceite a permissão do Firewall do Windows caso apareça (mantenha a janela minimizada enquanto assistir).
   * *(Opcional)* Para rodar oculto em segundo plano sem janela aberta, execute `MeuStreamMux.vbs`.
3. **Configure e instale no Nuvio:**
   * Abra `http://localhost:7000/configure` no navegador, adicione seus addons e clique em **Salvar Configurações**.
   * Clique em **Copiar Link para o Nuvio** (já gera com o IPv4 da sua rede local) e instale no Nuvio do PC ou da Smart TV (Fire TV / Android TV).

---

## Dicas importantes

* **Primeira busca (até 15s):** Na primeira abertura de um título, aguarde até 15 segundos para a sondagem e pareamento das faixas. Nas aberturas seguintes, o cache de 24h entrega quase instantaneamente.
* **Rede Wi-Fi Privada:** Para que a Smart TV consiga acessar o servidor no PC, verifique se a rede Wi-Fi do Windows está configurada como **Perfil Privado** (e não *Rede Pública*).
