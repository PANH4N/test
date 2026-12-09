# Infinity — Matrix Broadcast (`vms-desktop`)

Plataforma de compartilhamento voluntário e monitoramento simultâneo de telas e janelas em rede local via WebRTC.

Resolve o gargalo de visibilidade operacional em equipes técnicas e salas de controle sem o alto consumo de banda de soluções NDI/RTSP e sem as limitações de layout das ferramentas comuns de videoconferência, oferecendo uma grade dinâmica de borda infinita (`1×1` a `4×4`) com assinatura seletiva de fluxos.

---

## Pré-requisitos

- **Python:** `3.12`, com suporte a ambiente virtual `.venv`
- **Servidor de mídia:** `livekit-server`
  - macOS: `brew install livekit`
  - Windows/Linux: binário oficial do LiveKit
- **Sistema operacional:**
  - Windows 10/11
  - macOS 13+ com permissão de Gravação de Tela
  - Linux com X11 ou Wayland
- **Front-end web em desenvolvimento:** runtime Node/Vite ou stack equivalente configurado em `frontend/package.json`

---

## Executando localmente

### 1. Preparar o ambiente Python

**Windows — PowerShell**

```powershell
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

**macOS / Linux**

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

### 2. Iniciar o servidor LiveKit

```bash
livekit-server --dev --bind 127.0.0.1
```

### 3. Gerar tokens de acesso

Os tokens gerados no modo de desenvolvimento possuem validade padrão de duas horas:

```bash
python -m vms.access panel central --dev
python -m vms.access client pc-01 --dev
```

### 4. Executar a Central e o Transmissor

Em terminal separado:

```bash
# Terminal 1 — Central de Monitoramento
python -m vms.desktop panel
```

```bash
# Terminal 2 — Estação Transmissora
python -m vms.desktop client
```

---

## Variáveis de ambiente

O modo `--dev` utiliza chaves padrão inseguras e deve ser usado apenas no endereço `127.0.0.1`.

Em rede local ou produção, configure as variáveis abaixo e execute os comandos sem a opção `--dev`.

| Variável | Obrigatória | Descrição |
| :--- | :---: | :--- |
| `LIVEKIT_API_KEY` | Sim | Chave usada pelo `vms.access` para assinar tokens JWT. Deve coincidir com a chave configurada no servidor LiveKit. |
| `LIVEKIT_API_SECRET` | Sim | Segredo usado na assinatura HMAC-SHA256 dos tokens. |
| `LIVEKIT_URL` | Não | URL de conexão do servidor. Exemplo: `wss://livekit.example.com`. Quando omitida, será usada a configuração definida em `vms/config.py`. |

---

## Arquitetura

O sistema utiliza o LiveKit como uma **SFU** (*Selective Forwarding Unit*). Cada transmissor realiza apenas um upload de vídeo para o servidor, enquanto a Central assina seletivamente somente os fluxos visíveis na matriz.

```mermaid
flowchart LR
    subgraph Estacoes["Estações Transmissoras"]
        C1["PC-01"]
        C2["PC-02"]
    end

    subgraph SFU["LiveKit Server"]
        Router["Roteador seletivo"]
        Auth["Validador JWT"]
    end

    subgraph Central["Central de Monitoramento"]
        Grid["Grade dinâmica"]
        Sidebar["Chat e participantes"]
    end

    C1 -->|"WebRTC publish<br/>1 uplink"| Router
    C2 -->|"WebRTC publish<br/>1 uplink"| Router
    Router -->|"Subscribe apenas dos canais visíveis"| Grid
    Auth -.->|"Valida token"| Router
    Sidebar -->|"Drag & Drop"| Grid
```

---

## Regras de negócio

### Assinatura seletiva

Ao reduzir a grade de `4×4` para `2×2`, os canais ocultos têm suas tracks WebRTC canceladas no servidor.

Os canais permanecem mapeados na Central e voltam a ser assinados automaticamente quando:

- a grade for expandida;
- a fonte continuar ativa;
- o canal estiver novamente visível.

### Roteamento e substituição

- Uma fonte já ativa pode ser enviada para outro canal.
- O fluxo não será duplicado ao mudar de posição.
- Soltar uma fonte sobre um canal ocupado substitui imediatamente a transmissão anterior.
- O layout da matriz pode ser ajustado sem interromper as conexões existentes.

### Grade infinita

- Os quadrantes não possuem divisórias visuais.
- O vídeo ocupa `100%` do slot disponível.
- A proporção original é preservada com recorte das bordas (*aspect-fill*).
- O modo Tela Cheia oculta os controles e legendas.
- Pressione `Esc` para retornar à Central.

### Política de resolução

- `1080p` é a resolução padrão.
- Também há suporte a `720p`.
- A taxa máxima é de `30 fps`.
- Janelas menores não recebem *upscaling*.

---

## Decisões arquiteturais

### ADR-001 — LiveKit em vez de P2P ou NDI

O LiveKit foi escolhido por proporcionar:

- upload único por transmissor;
- menor latência;
- roteamento seletivo de tracks;
- menor uso de banda em relação ao NDI/RTSP;
- melhor escalabilidade em redes locais.

### ADR-002 — Assinatura seletiva e ausência de upscaling

Essas decisões reduzem:

- a sobrecarga de decodificação em grades `4×4`;
- o uso de CPU da Central;
- o consumo de largura de banda;
- a perda de nitidez em textos, interfaces e planilhas.

### ADR-003 — Interface inspirada no BigBlueButton

A interface adota:

- painel à direita;
- área esquerda dedicada à matriz;
- chat geral unificado;
- participantes representados por entradas expansíveis;
- telas individuais acessíveis dentro de cada participante.

---

## Runbooks operacionais

<details>
<summary><strong>Runbook 01 — Queda de FPS ou alto uso de CPU</strong></summary>

### Sintomas

- Vídeos travando ou apresentando atraso.
- Alto uso de CPU na Central.
- Grade `4×4` instável.

### Ações imediatas

1. Reduza temporariamente para `2×2` ou `1×1`.
2. Suspender a assinatura dos canais excedentes.
3. Solicite a transmissão em `720p`, caso necessário.
4. Reinicie compartilhamentos instáveis.

### Resolução

- Pause compartilhamentos desnecessários.
- Encerre transmissões em máquinas com hardware limitado.
- Verifique instabilidades em redes Wi-Fi.
- Reinicie o cliente após a estabilização da rede.

</details>

<details>
<summary><strong>Runbook 02 — Falha de autenticação ou conexão</strong></summary>

### Sintomas

- Transmissor ou Central não consegue entrar na sala.
- Conexão recusada após executar *Conectar* ou *Transmitir*.
- Token expirado ou rejeitado.

### Diagnóstico

1. Verifique a validade do token.
2. Confirme se o endereço usa `ws://` ou `wss://` corretamente.
3. Compare `LIVEKIT_API_KEY` e `LIVEKIT_API_SECRET` entre o emissor e o servidor.
4. Confirme que a identidade da estação é única.

### Resolução

Gere um novo token:

```bash
python -m vms.access panel central
python -m vms.access client pc-01
```

Para cada estação, utilize uma identidade única:

- `central`
- `pc-01`
- `pc-02`

Mantenha todos os participantes conectados à mesma sala.

### Prevenção

- Automatizar a emissão e a rotação de tokens.
- Documentar as portas TCP/UDP utilizadas em `docs/deployment.md`.
- Usar URLs `wss://` em ambientes HTTPS ou remotos.
- Nunca reutilizar chaves padrão em produção.

</details>

<details>
<summary><strong>Runbook 03 — Tela preta ou nenhuma fonte disponível</strong></summary>

### Sintomas

- O transmissor conecta, mas a lista de fontes está vazia.
- Apenas o fundo da tela é exibido.
- Janelas individuais não aparecem na captura.

### macOS

1. Abra **Ajustes do Sistema**.
2. Acesse **Privacidade e Segurança**.
3. Abra **Gravação de Tela**.
4. Autorize o terminal ou o aplicativo Python.
5. Reinicie o cliente.

### Linux

1. Verifique se o `xdg-desktop-portal` está ativo no Wayland.
2. Caso necessário, utilize uma sessão X11 compatível.
3. Reinicie o transmissor após alterar a sessão gráfica.
4. Confirme que o backend de captura suportado pelo PySide6 está disponível.

</details>

---

## Testes e implantação

- Adicionar e documentar o comando da suíte de testes em `tests/`.
- Vincular o pipeline de build ou guia de implantação em `docs/deployment.md`.
- Inserir o link da Wiki, Confluence ou Notion da equipe no README do projeto.
- Registrar as portas TCP/UDP necessárias para o ambiente operacional.
- Padronizar os artefatos de empacotamento para Windows, macOS e Linux.
