# Ponte Segura Android → Windows (VPN Mesh, ACL Stateful e Ingestão Unidirecional)

Arquitetura de rede privada e ingestão isolada de arquivos entre um smartphone Android e uma estação Windows 11, projetada sob o **princípio do menor privilégio** para transferir comprovantes e arquivos `.csv` sem nuvem de terceiros e sem expor portas administrativas da estação de trabalho.

## Arquitetura

```text
[Estação Windows 11 · tag:PC]
        │
        │  Túnel WireGuard (Tailscale) + ACL stateful
        │  Saída permitida: TCP 5555 (adb) | TCP/UDP 22000 (Syncthing BEP)
        ▼
[Smartphone Android · tag:celular]
        │
        │  Syncthing (Send Only) ──► (Receive Only)
        │  Filtro case-insensitive (.stignore allowlist)
        ▼
[Pasta de Quarentena Local: C:\ponte_quarentena]
        │
        ▼
[Ingestão no Excel via Power Query (somente texto puro .csv)]
```

## Camadas e decisões de segurança

| Camada | Implementação | Objetivo técnico |
| :--- | :--- | :--- |
| **Rede privada** | Tailscale sobre WireGuard | Túnel criptografado ponto a ponto com travessia de NAT/CGNAT sem abrir portas no roteador |
| **Controle de acesso** | ACL *stateful* baseada em tags (`tag:PC` → `tag:celular`) | Impedir que o dispositivo móvel inicie conexões novas para portas da estação (ex.: `445`, `3389`, `22`) |
| **Transporte de arquivos** | Syncthing (`Send Only` → `Receive Only`) | Sincronização P2P sem nuvem pública, com GUI restrita a `127.0.0.1:8384` e autenticação |
| **Filtragem de entrada** | Arquivo `.stignore` com *allowlist* e bloqueio recursivo | Aceitar apenas `.csv`, `.txt`, `.pdf`, `.jpg` e `.png`, descartando executáveis e scripts |
| **Privacidade de dados** | Separação entre quarentena local e repositório Git | Nenhum comprovante real, IP público ou dado financeiro entra no controle de versão |

## Política de ACL (exemplo anonimizado)

```json
{
  "tagOwners": {
    "tag:PC": ["autogroup:admin"],
    "tag:celular": ["autogroup:admin"]
  },
  "acls": [
    {
      "action": "accept",
      "src": ["tag:PC"],
      "dst": ["tag:celular:5555", "tag:celular:22000"]
    }
  ]
}
```

## Filtro de quarentena (`.stignore`)

```text
(?i)!*.csv
(?i)!*.txt
(?i)!*.pdf
(?i)!*.jpg
(?i)!*.png
(?i)**.bat
(?i)**.exe
(?i)**.ps1
(?i)**.apk
(?i)**.js
*
```

## Evidências de validação (dados fictícios ilustrativos)

- **Travessia de NAT/CGNAT no 4G:** `tailscale ping 100.64.0.25` fechou rota direta (`direct`) via `198.51.100.42:41820` com latência de `41ms`.
- **Bloqueio de porta fora da política:** `Test-NetConnection 100.64.0.25 -Port 80` pela interface `Tailscale` retornou `TcpTestSucceeded : False`.
- **Ingestão e filtragem:** transferência de `comprovante_exemplo.jpg` (`245.120` bytes) concluída para `C:\ponte_quarentena` enquanto instaladores e scripts (como `.apk` e `.bat`) permaneceram bloqueados pelo `.stignore`.

## Troubleshooting documentado

| Sintoma observado | Causa raiz | Resolução aplicada |
| :--- | :--- | :--- |
| Túnel `offline` ao desligar o Wi-Fi | Dados móveis sem acesso ativo à internet (camada subjacente indisponível para a *overlay*) | Restabelecida conectividade móvel e ajustado uso de bateria do app para modo irrestrito |
| `ping` (ICMP) respondendo mesmo após salvar ACL restritiva | Regras numéricas no Tailscale também permitem ICMP no mesmo par de endereços | Validação migrada para teste de porta TCP específica via `Test-NetConnection -Port 80` |
| Pausa na varredura inicial do Syncthing (abaixo de `1%` livre) | Trava de espaço mínimo livre para o banco `index-v2` na unidade `C:` | Liberação de espaço em disco na unidade `C:` e nova varredura |
| Itens de teste aparecendo como `<DIR>` e escapando do filtro inicial | Criação de diretórios com extensão no nome e ausência de flag *case-insensitive* / recursiva | Reescrita do `.stignore` com `(?i)` e padrões `**` para bloqueio explícito de extensões executáveis |

## Estrutura do repositório

- `README.md`: documentação da arquitetura, regras de segurança e *troubleshooting*.
- `.gitignore`: bloqueio de comprovantes, pastas de quarentena e planilhas pessoais.
- `exemplo_anonimizado.csv`: base fictícia padronizada (separador `;`) pronta para importação via Power Query no Excel.
